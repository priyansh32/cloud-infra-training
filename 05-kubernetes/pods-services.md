# Kubernetes Pods and Services

## Overview

Pods and Services are the fundamental runtime units of Kubernetes. A Pod is the smallest deployable unit (one or more containers sharing a network namespace and storage). A Service is the stable network abstraction over a dynamic set of Pods. Understanding their lifecycle, networking model, and operational characteristics is foundational.

---

## Architecture Diagram

### Pod Networking

```
Pod: my-api (10.244.1.15)
┌─────────────────────────────────────┐
│  Network Namespace (shared)         │
│  ┌─────────────┐  ┌──────────────┐  │
│  │ app         │  │ istio-proxy  │  │
│  │ :8080       │  │ :15001       │  │
│  └─────────────┘  └──────────────┘  │
│                                     │
│  Volumes (shared):                  │
│    /var/log, /tmp (emptyDir)         │
│    /etc/config (ConfigMap mount)    │
│    /etc/secrets (Secret mount)      │
└─────────────────────────────────────┘
```

### Service Types

```
ClusterIP (default):
  Internal-only virtual IP
  10.96.50.100:8080 → random pod endpoint
  Accessible only within cluster

NodePort:
  Exposes service on every node's IP at a static port (30000-32767)
  External: <NodeIP>:30080 → ClusterIP → pod
  Use: dev/test, not production (not HA by itself)

LoadBalancer:
  Provisions cloud load balancer (AWS NLB/ALB)
  External: <cloud-LB-IP>:80 → NodePort → ClusterIP → pod
  Use: production external traffic

ExternalName:
  CNAME to an external DNS name
  No proxying, just DNS alias
  Use: migrating from external service to in-cluster
```

---

## Deep Technical Explanation

### Pod Lifecycle

```
Pending → Running → Succeeded/Failed
  │                      │
  │ kubelet creates       │ container exits
  │ containers            │
  │                      │
  │ Init containers run   │
  │ (in order)           │
  │                      │
  │ Main containers start │
  │ (in parallel)        │
  │                      │
  │ Probes start         │
  │ liveness:  kill+restart on failure
  │ readiness: remove from service endpoints on failure
  │ startup:   disable other probes until passes
```

### Complete Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
  namespace: production
  labels:
    app: api-server
    version: v1.5.0
spec:
  replicas: 6
  selector:
    matchLabels:
      app: api-server
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2          # Create 2 extra pods before removing old
      maxUnavailable: 0    # Never remove pod before replacement is ready
  minReadySeconds: 30      # Wait 30s after Ready before considering pod available
  template:
    metadata:
      labels:
        app: api-server
        version: v1.5.0
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
    spec:
      serviceAccountName: api-server
      terminationGracePeriodSeconds: 60
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: api-server
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: api-server
            topologyKey: kubernetes.io/hostname  # Max 1 pod per node
      containers:
      - name: api
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/api:v1.5.0
        ports:
        - name: http
          containerPort: 8080
        - name: metrics
          containerPort: 9090
        env:
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: host
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "1000m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
          timeoutSeconds: 5
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        startupProbe:
          httpGet:
            path: /healthz
            port: 8080
          failureThreshold: 30    # Allow 30 × 10s = 5 minutes to start
          periodSeconds: 10
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 15"]  # Allow LB to drain
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: ["ALL"]
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: tmp
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: api-server
  namespace: production
spec:
  selector:
    app: api-server
  ports:
  - name: http
    port: 8080
    targetPort: http
  - name: metrics
    port: 9090
    targetPort: metrics
  type: ClusterIP
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 3
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
      policies:
      - type: Percent
        value: 10    # Remove at most 10% of pods per minute
        periodSeconds: 60
    scaleUp:
      policies:
      - type: Pods
        value: 4     # Add at most 4 pods per 15 seconds (fast scale-up)
        periodSeconds: 15
```

---

## Debugging Scenario

### Problem: Pods keep restarting (CrashLoopBackOff)

```bash
# Step 1: Check restart count and last exit code
kubectl get pods -n production
# NAME            READY   STATUS             RESTARTS   AGE
# api-pod-xxx     0/1     CrashLoopBackOff   12         30m

kubectl describe pod api-pod-xxx -n production
# Look at "Last State" → "Exit Code"
# Exit Code 1: application error
# Exit Code 137: OOMKilled (killed by kernel, memory limit)
# Exit Code 143: SIGTERM received (graceful shutdown, then SIGKILL)

# Step 2: Check logs (previous container)
kubectl logs api-pod-xxx -n production --previous
# "--previous" shows logs from the crashed container, not the current

# Step 3: Check liveness probe
kubectl describe pod api-pod-xxx | grep -A10 Liveness
# Is initialDelaySeconds too low? Is the path correct?

# Step 4: Check resource limits (OOM)
kubectl describe pod api-pod-xxx | grep -A5 "Limits\|OOM"

# Step 5: Exec into a running instance (if any)
kubectl exec -it api-pod-yyy -n production -- /bin/sh
# Run the failing command manually to see the error

# Step 6: Check events for the pod
kubectl get events -n production --field-selector involvedObject.name=api-pod-xxx
```

---

## Interview Questions

1. **What is the difference between a Deployment and a StatefulSet?** Deployment: pods are interchangeable, random names, no guaranteed ordering, shared PVCs not practical. StatefulSet: pods have stable identities (pod-0, pod-1...), ordered creation/deletion, each pod gets its own PVC from a volumeClaimTemplate, stable DNS names (pod-0.service.namespace.svc.cluster.local). Use StatefulSet for: databases, Kafka, ZooKeeper, any application that requires stable identity.

2. **Explain the difference between CPU requests and CPU limits.** CPU `requests` determine scheduling: the pod is only placed on a node with enough available CPU. They also determine the CFS weight for CPU-sharing between pods. CPU `limits` cap how much CPU the pod can use via CFS quotas — exceeding the limit results in throttling, not OOMKill. Set requests to average usage; set limits conservatively higher. Avoid CPU limits for latency-sensitive services (throttling adds unpredictable latency).

3. **What is a headless Service and when do you use it?** A headless Service (`clusterIP: None`) does not allocate a virtual IP. Instead, DNS resolves to the individual Pod IPs directly. Used for: StatefulSets (direct pod addressing), Cassandra/Elasticsearch clusters (peer discovery), custom load balancing in the application. Also enables `pod-0.service.namespace.svc.cluster.local` DNS for StatefulSet pods.

4. **How does a rolling update work and how do you prevent traffic loss during it?** Kubernetes creates `maxSurge` new pods, waits until they're Ready (readinessProbe passes), then terminates `maxUnavailable` old pods. Traffic loss occurs if: readiness probe passes before app is ready, LB doesn't drain before pod terminates, or terminationGracePeriodSeconds is too short. Fix: proper readinessProbe, `preStop` sleep hook (15s), sufficient `terminationGracePeriodSeconds` (60s).

5. **What happens to traffic when a pod is being terminated?** Kubernetes sends SIGTERM to PID 1 → pod is removed from Service endpoints (but LB may not update immediately) → `terminationGracePeriodSeconds` timer starts → SIGKILL if timer expires. The race condition: traffic may still arrive for a few seconds after SIGTERM (LB update lag). The `preStop` sleep hook adds delay before SIGTERM, allowing the LB to drain connections first.

---

## Key Takeaways

- Pods share a network namespace — all containers in a pod use the same IP and see each other via localhost
- Readiness probe controls traffic routing; liveness probe controls container restart — never conflate them
- `preStop` sleep + sufficient `terminationGracePeriodSeconds` are required for zero-downtime rolling updates
- HPA scales based on metrics — configure `behavior` to control scale-down speed (avoid oscillation)
- Topology spread constraints + pod anti-affinity ensure pods are distributed across nodes and AZs
- StatefulSets provide stable identity for databases and distributed systems — use for anything stateful