# Kubernetes Ingress

## Overview

Ingress is the Kubernetes API resource that manages external HTTP/HTTPS access to Services within a cluster. It provides L7 routing by hostname and path, TLS termination, and load balancing — all via a single externally-exposed endpoint. An **Ingress controller** (nginx, Traefik, AWS Load Balancer Controller, Envoy/Contour) watches Ingress resources and programs the underlying proxy accordingly.

Without Ingress, you'd need a separate `LoadBalancer` Service per microservice — expensive and unmanageable at scale.

---

## Why It Matters in Cloud Infrastructure

- Ingress is the entry point for all external HTTP traffic into a Kubernetes cluster — misconfiguration exposes services unintentionally
- TLS termination and certificate lifecycle (via cert-manager) is managed at the Ingress layer
- Annotations expose controller-specific features: WAF integration, rate limiting, auth, CORS, timeout tuning
- AWS LBC (Load Balancer Controller) creates real ALBs from Ingress resources — understanding this is critical for EKS operations

---

## Architecture Diagram

### Ingress Traffic Flow

```
Internet
    │
    ▼
[Cloud LB]  ← Provisioned by Ingress Controller (NLB or ALB)
    │
    ▼
[Ingress Controller Pods]  ← nginx, Traefik, or AWS LBC
    │  (reads Ingress resources, configures proxy rules)
    │
    ├── Host: api.example.com + Path: /api/*  → Service: api-svc:8080
    ├── Host: api.example.com + Path: /       → Service: web-svc:3000
    └── Host: auth.example.com               → Service: auth-svc:8443

TLS Termination:
    cert-manager issues cert → stored in Secret → referenced in Ingress TLS block
    → Ingress controller terminates HTTPS, proxies HTTP internally
```

### nginx Ingress Controller Architecture

```
┌────────────────────────────────────────────────────────────────┐
│  nginx Ingress Controller (Deployment)                         │
│                                                                │
│  Kubernetes Watch Loop:                                        │
│    Ingress CRDs + Services + Endpoints → nginx.conf           │
│                                                                │
│  nginx config generated per Ingress rule:                      │
│    server { server_name api.example.com;                       │
│      location /api/ { proxy_pass http://api-svc:8080; }       │
│      location /    { proxy_pass http://web-svc:3000;  }       │
│    }                                                           │
└────────────────────────────────────────────────────────────────┘
```

---

## Deep Technical Explanation

### pathType Semantics

```
pathType: Exact
  /api/v1 matches ONLY /api/v1
  Does NOT match /api/v1/ or /api/v1/users

pathType: Prefix
  /api matches /api, /api/, /api/v1, /api/v2/users
  Longest prefix wins when multiple rules match
  /api/v2 (more specific) wins over /api (less specific)

pathType: ImplementationSpecific
  Behavior defined by the Ingress controller
  nginx: regex support, Traefik: advanced matchers
```

### IngressClass

IngressClass decouples the Ingress resource from a specific controller. Multiple controllers can coexist in the same cluster:

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
  annotations:
    ingressclass.kubernetes.io/is-default-class: "true"  # default for unspecified Ingresses
spec:
  controller: k8s.io/ingress-nginx
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb
spec:
  controller: ingress.k8s.aws/alb
```

---

## Example Code

### nginx Ingress — Production Config

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: production
  annotations:
    # Redirect HTTP → HTTPS
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"

    # Timeouts
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"

    # Body size limit
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"

    # Rate limiting (per source IP)
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/limit-connections: "20"
    nginx.ingress.kubernetes.io/limit-burst-multiplier: "5"

    # CORS
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://app.example.com"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, DELETE, OPTIONS"

    # Security headers via snippet
    nginx.ingress.kubernetes.io/configuration-snippet: |
      more_set_headers "X-Frame-Options: DENY";
      more_set_headers "X-Content-Type-Options: nosniff";
      more_set_headers "Referrer-Policy: strict-origin-when-cross-origin";
      more_set_headers "Strict-Transport-Security: max-age=31536000; includeSubDomains; preload";

    # cert-manager will issue/renew this cert
    cert-manager.io/cluster-issuer: letsencrypt-prod

spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.example.com
    - www.example.com
    secretName: api-example-com-tls   # cert-manager writes here
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /api/v1
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /api/v2
        pathType: Prefix
        backend:
          service:
            name: api-v2-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 3000
  - host: www.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 3000
```

### AWS Load Balancer Controller — ALB Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-alb-ingress
  namespace: production
  annotations:
    # Scheme: internet-facing or internal
    alb.ingress.kubernetes.io/scheme: internet-facing

    # Target type: ip = direct pod routing (bypass NodePort)
    alb.ingress.kubernetes.io/target-type: ip

    # TLS via ACM certificate
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789:certificate/xxx
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/actions.ssl-redirect: |
      {"type":"redirect","redirectConfig":{"protocol":"HTTPS","statusCode":"HTTP_301"}}

    # WAF integration
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:us-east-1:123456789:regional/webacl/prod/xxx

    # Share one ALB across multiple Ingress resources (cost optimization)
    alb.ingress.kubernetes.io/group.name: production-shared-alb
    alb.ingress.kubernetes.io/group.order: "10"

    # Health check
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "10"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"

    # Access logs
    alb.ingress.kubernetes.io/load-balancer-attributes: |
      access_logs.s3.enabled=true,access_logs.s3.bucket=prod-alb-logs,idle_timeout.timeout_seconds=60

    # Subnets — must have kubernetes.io/role/elb: 1 tag
    alb.ingress.kubernetes.io/subnets: subnet-aaaa,subnet-bbbb,subnet-cccc
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ssl-redirect
            port:
              name: use-annotation
  - host: api.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 3000
```

### cert-manager Integration

```yaml
# ClusterIssuer: defines how to get certs (Let's Encrypt)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
    # HTTP-01: cert-manager creates a temporary Ingress rule
    - http01:
        ingress:
          ingressClassName: nginx
    # DNS-01 (for wildcard certs): cert-manager updates Route53
    - dns01:
        route53:
          region: us-east-1
          hostedZoneID: Z1234567890ABC
      selector:
        dnsNames:
        - "*.example.com"

---
# Certificate resource (auto-created when cert-manager.io/cluster-issuer annotation present)
# Or create explicitly for more control:
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-example-com-tls
  namespace: production
spec:
  secretName: api-example-com-tls     # Where cert+key are stored
  duration: 2160h                     # 90 days
  renewBefore: 360h                   # Renew 15 days before expiry
  dnsNames:
  - api.example.com
  - www.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

### Traefik Ingress (with IngressRoute CRD)

```yaml
# Traefik's native CRD is more expressive than standard Ingress
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRoute
metadata:
  name: api-ingressroute
  namespace: production
spec:
  entryPoints:
  - websecure
  routes:
  - match: Host(`api.example.com`) && PathPrefix(`/api`)
    kind: Rule
    services:
    - name: api-service
      port: 8080
    middlewares:
    - name: rate-limit
    - name: auth-headers
  tls:
    certResolver: letsencrypt
---
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: rate-limit
  namespace: production
spec:
  rateLimit:
    average: 100
    burst: 200
```

---

## Debugging Scenario

### Problem: Ingress returns 502 Bad Gateway for one specific path

**Symptoms**: `GET /api/v2/orders` returns 502. All other paths work.

```bash
# Step 1: Check Ingress resource is valid
kubectl describe ingress api-ingress -n production
# Events section — look for warnings like:
# "no endpoints for service api-v2-service"
# "failed to update nginx configuration"

# Step 2: Verify the backend Service exists and has endpoints
kubectl get svc api-v2-service -n production
kubectl get endpoints api-v2-service -n production
# If ENDPOINTS shows <none>: pods not ready or selector mismatch

# Step 3: Test backend directly (bypass Ingress)
kubectl port-forward svc/api-v2-service 8080:8080 -n production &
curl http://localhost:8080/v2/orders
# Does it return 502 here? → problem is in the service, not Ingress

# Step 4: Check nginx controller logs for errors
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller \
  | grep -E "error|502|api-v2" | tail -30

# Step 5: Check nginx config was updated correctly
kubectl exec -n ingress-nginx deployment/ingress-nginx-controller \
  -- nginx -T | grep -A10 "api-v2"

# Step 6: Check pod readiness
kubectl get pods -n production -l app=api-v2
# Must show READY 1/1

# Step 7: Check if it's a timeout issue (upstream slow, not unreachable)
# If 502 appears after exactly 60s → upstream timeout
# Increase: nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
```

**Root cause**: The `api-v2-service` selector was `app: api-v2` but the pods had label `app: api-service-v2`. The selector mismatch meant no endpoints were registered, causing nginx to receive connection refused — translated to 502.

**Fix**:
```bash
kubectl patch service api-v2-service -n production \
  -p '{"spec":{"selector":{"app":"api-service-v2"}}}'
```

---

## Interview Questions

1. **What is the difference between a Kubernetes Ingress and a Service of type LoadBalancer?**

   A `LoadBalancer` Service usually provisions one cloud LB per Service (cost varies by cloud, region, and LB type) and doesn't support native multi-route HTTP host/path rules by itself. Ingress provides centralized L7 routing through one entry point: one LB can route to many services by hostname and path. Use `LoadBalancer` for L4 exposure (raw TCP/UDP, MQTT, custom protocols) or when you need a dedicated LB. Use Ingress for HTTP/HTTPS and HTTP/2 workloads (including gRPC where supported by the controller/LB).

2. **Explain how cert-manager integrates with Ingress to automate TLS.**

   cert-manager watches Ingress resources for the `cert-manager.io/cluster-issuer` annotation. When found, it creates a `Certificate` resource, fulfills the ACME challenge (HTTP-01 by creating a temporary Ingress rule, or DNS-01 by updating Route53), receives the signed certificate, and stores the key+cert in a Kubernetes Secret referenced by the Ingress `tls.secretName` field. It monitors expiry and renews automatically before `renewBefore`.

3. **What is the AWS Load Balancer Controller and how does it differ from nginx Ingress?**

   AWS LBC runs in EKS and translates Ingress resources into real AWS ALBs. With `target-type: ip`, it routes directly to pod IPs (bypassing NodePort) using ALB target groups. This means each pod is a target — no kube-proxy DNAT hops. nginx Ingress runs as pods inside the cluster and proxies traffic itself; the LBC delegates all proxy work to AWS ALB.

4. **What is `group.name` in AWS LBC and why is it useful?**

   The `alb.ingress.kubernetes.io/group.name` annotation allows multiple Ingress resources to share a single ALB. Without it, each Ingress creates its own ALB (expensive). With a shared group, all Ingresses in the group contribute rules to one ALB, ordered by `group.order`. This is critical for cost optimization in clusters with many services.

5. **How do you implement canary deployments using Ingress?**

   nginx Ingress supports canary via annotations: `nginx.ingress.kubernetes.io/canary: "true"` and `nginx.ingress.kubernetes.io/canary-weight: "5"` (5% traffic). A second Ingress resource with the same host/path but pointing to the canary service gets 5% of traffic. AWS LBC supports weighted target groups. Service mesh (Istio VirtualService) is more powerful for canary with header-based routing.

6. **What happens when an Ingress controller pod crashes?**

   The proxy (nginx/Envoy) stops accepting connections → traffic to all services behind it drops. This is why the Ingress controller should run as a Deployment with multiple replicas, spread across nodes (pod anti-affinity), and protected by a PodDisruptionBudget. The cloud LB in front does health checks on the controller pods and stops routing to failed ones.

7. **Explain IngressClass and when you'd have multiple Ingress controllers in one cluster.**

   IngressClass decouples the Ingress resource from a specific controller implementation. Multiple controllers coexist: nginx for most HTTP services, AWS LBC for services needing WAF integration, Traefik for services needing its specific middleware features. Each Ingress specifies `ingressClassName: nginx` or `ingressClassName: alb` to select the controller. Without IngressClass, all controllers would try to handle all Ingress resources — conflict.

---

## Key Takeaways

- Ingress provides L7 HTTP routing (hostname + path) through a single external LB — far more cost-efficient than one LB per Service
- IngressClass selects which controller handles a given Ingress resource — multiple controllers can coexist
- cert-manager automates the full TLS lifecycle: issuance, storage in Secrets, and renewal before expiry
- AWS LBC with `target-type: ip` routes directly to pod IPs — better performance than NodePort, required for Fargate
- Use `group.name` on AWS LBC to share ALBs across multiple Ingress resources — significant cost saving
- Always set proxy timeouts, body size limits, and security headers via controller annotations
- Ingress controller HA requires multiple replicas + pod anti-affinity + PodDisruptionBudget
