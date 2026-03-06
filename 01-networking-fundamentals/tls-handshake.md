# TLS Handshake

## Overview

Transport Layer Security (TLS) is the cryptographic protocol that provides authentication, confidentiality, and integrity for networked communications. As a cloud infrastructure engineer at a cybersecurity company, TLS is not just something you "enable" — you need to understand the full handshake mechanics, cipher suite selection, certificate chain validation, and how TLS termination decisions affect your architecture.

TLS 1.3 is the current standard. TLS 1.2 is still widely deployed. TLS 1.0/1.1 are deprecated and disabled by modern systems.

---

## Why It Matters in Cloud Infrastructure

- **mTLS (mutual TLS)** is the authentication mechanism in service meshes (Istio, Linkerd) and zero-trust networks
- **TLS termination** architecture decisions (at load balancer vs. at service) affect latency, observability, and security posture
- **Certificate management** (rotation, expiry) is a top cause of outages — automated with cert-manager in Kubernetes
- **SNI (Server Name Indication)** is how load balancers and proxies route HTTPS traffic without decrypting it
- **TLS inspection** is a key capability in NGFW/CASB products — requires understanding of the full handshake

---

## Architecture Diagram

### TLS 1.3 Handshake (1-RTT)

```
Client                                     Server
  |                                           |
  |--- ClientHello --------------------------->|
  |    (supported versions, cipher suites,    |
  |     key_share: client's DH public key,    |
  |     SNI: api.example.com)                 |
  |                                           |
  |<-- ServerHello ----------------------------|
  |    (chosen version + cipher,              |
  |     key_share: server's DH public key)    |
  |                                           |
  |    [Both sides derive session keys        |
  |     from DH key exchange at this point]   |
  |                                           |
  |<-- {EncryptedExtensions} -----------------|
  |<-- {Certificate} -------------------------|
  |<-- {CertificateVerify} ------------------|
  |<-- {Finished} ----------------------------|
  |                                           |
  |--- {Finished} ---------------------------->|
  |                                           |
  |<=== Encrypted Application Data ==========>|
```

### TLS 1.2 Handshake (2-RTT)

```
Client                                     Server
  |                                           |
  |--- ClientHello --------------------------->|
  |<-- ServerHello ----------------------------|
  |<-- Certificate ----------------------------|
  |<-- ServerHelloDone ------------------------|
  |                                           |
  |--- ClientKeyExchange ---------------------->|  (RSA: encrypted premaster secret)
  |--- ChangeCipherSpec ----------------------->|  (or ECDHE public key)
  |--- Finished ------------------------------>|
  |                                           |
  |<-- ChangeCipherSpec ----------------------|
  |<-- Finished ------------------------------|
  |                                           |
  |<=== Encrypted Application Data ==========>|
```

### TLS Termination Patterns

```
Pattern 1: Terminate at Load Balancer (L7)
─────────────────────────────────────────
Client ──[TLS]──> ALB ──[plaintext/TLS]──> Pods
                   ↑
             Certificate lives here
             End-to-end encryption optional (re-encrypt)

Pattern 2: Passthrough (SNI-based routing)
──────────────────────────────────────────
Client ──[TLS]──> NLB ──[TLS, unchanged]──> Pods
                   ↑
             No decryption
             Routing by SNI header only

Pattern 3: mTLS End-to-End (Service Mesh)
──────────────────────────────────────────
Client ──[mTLS]──> Sidecar ──[mTLS]──> Sidecar ──> App
                    Envoy              Envoy
              (Istio manages certificates via SPIFFE/SVID)
```

---

## Deep Technical Explanation

### Certificate Chain Validation

When a TLS connection is established, the client must verify:

1. **Signature validity**: Each certificate in the chain must be signed by the next CA
2. **Expiry**: `notBefore` and `notAfter` fields must encompass current time
3. **Revocation**: Certificate not in CRL (Certificate Revocation List) or OCSP check returns "good"
4. **Key Usage**: Certificate must be authorized for the intended purpose (e.g., `TLS Web Server Authentication`)
5. **SANs (Subject Alternative Names)**: The hostname must match a SAN entry (CN matching is deprecated)

```
[Root CA] ← self-signed, in trust store
    |
    | signs
    v
[Intermediate CA] ← must be sent by server
    |
    | signs
    v
[Leaf Certificate] ← must match SNI/hostname
```

**Common mistake**: Server not sending the intermediate CA certificate. Client fails to build chain, connection rejected with "unable to verify certificate chain."

### Cipher Suites

A cipher suite specifies the algorithms for:
- **Key exchange**: ECDHE (Elliptic Curve Diffie-Hellman Ephemeral) — provides forward secrecy
- **Authentication**: RSA or ECDSA signature on the certificate
- **Bulk encryption**: AES-128-GCM or AES-256-GCM (authenticated encryption)
- **MAC/AEAD**: GCM or ChaCha20-Poly1305

TLS 1.3 simplified cipher suites (only 5 options, all with forward secrecy):
```
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
TLS_AES_128_CCM_SHA256
TLS_AES_128_CCM_8_SHA256
```

### Forward Secrecy

Ephemeral Diffie-Hellman (DHE/ECDHE) generates a fresh key pair per session. Even if the server's long-term private key is compromised, past session keys cannot be derived. This is why TLS 1.3 mandates forward secrecy — RSA key exchange (where client encrypts premaster secret with server's public key) is gone.

### SNI (Server Name Indication)

SNI is a TLS extension in the ClientHello that tells the server which hostname the client is connecting to. This allows:
- One IP to host multiple TLS certificates (virtual hosting)
- Load balancers to route HTTPS traffic by hostname without decryption

**SNI is not encrypted in TLS 1.2**. An observer on the network sees which domain you're connecting to. TLS 1.3's **Encrypted Client Hello (ECH)** (formerly ESNI) encrypts the ClientHello, hiding the SNI.

### OCSP Stapling

Instead of the client making an OCSP request to the CA (slow, privacy-leaking), the server periodically fetches and caches the OCSP response ("staples" it) and sends it during the TLS handshake. This eliminates the extra RTT for revocation checking.

### mTLS — Mutual TLS

In standard TLS, only the server is authenticated (via certificate). In mTLS, both sides present certificates:

```
Client                                     Server
  |--- ClientHello --------------------------->|
  |<-- ServerHello, Certificate, CertReq ------|
  |--- Certificate (client cert) ------------->|
  |--- CertificateVerify (signed proof) ------>|
  |--- Finished ------------------------------>|
  |<-- Finished -------------------------------|
```

In Kubernetes service meshes (Istio), every pod gets a SPIFFE SVID (cryptographic identity) via the SPIFFE/SPIRE framework. Istio's control plane (istiod) issues short-lived certificates using the pod's ServiceAccount identity. All pod-to-pod traffic is automatically mTLS — the sidecar handles it transparently.

---

## Example Code / Commands

### Inspect TLS Handshake with OpenSSL

```bash
# Full TLS handshake details
openssl s_client -connect api.example.com:443 -servername api.example.com

# Show certificate chain
openssl s_client -connect api.example.com:443 -showcerts 2>/dev/null | \
  openssl x509 -noout -text

# Check certificate expiry
echo | openssl s_client -connect api.example.com:443 2>/dev/null | \
  openssl x509 -noout -dates

# Force TLS 1.2
openssl s_client -connect api.example.com:443 -tls1_2

# Force TLS 1.3
openssl s_client -connect api.example.com:443 -tls1_3

# Check cipher suite
openssl s_client -connect api.example.com:443 2>/dev/null | grep "Cipher"

# Test client certificate (mTLS)
openssl s_client -connect api.example.com:443 \
  -cert client.crt \
  -key client.key \
  -CAfile ca.crt
```

### Certificate Inspection

```bash
# Decode a PEM certificate
openssl x509 -in cert.pem -noout -text

# Check SANs
openssl x509 -in cert.pem -noout -ext subjectAltName

# Check expiry
openssl x509 -in cert.pem -noout -dates

# Verify certificate chain
openssl verify -CAfile ca-chain.pem leaf-cert.pem

# Check private key matches certificate
openssl x509 -noout -modulus -in cert.pem | md5sum
openssl rsa -noout -modulus -in key.pem | md5sum
# These must match

# Generate self-signed cert (for testing)
openssl req -x509 -nodes -newkey rsa:4096 \
  -keyout key.pem -out cert.pem \
  -days 365 \
  -subj "/CN=api.example.com" \
  -addext "subjectAltName=DNS:api.example.com,DNS:*.example.com"
```

### Kubernetes cert-manager

```yaml
# ClusterIssuer using Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
---
# Certificate resource
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
  namespace: production
spec:
  secretName: api-tls-secret
  duration: 2160h   # 90 days
  renewBefore: 360h # renew 15 days before expiry
  dnsNames:
  - api.example.com
  - api-internal.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

### Nginx TLS Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/ssl/certs/api.crt;
    ssl_certificate_key /etc/ssl/private/api.key;

    # Only TLS 1.2 and 1.3
    ssl_protocols TLSv1.2 TLSv1.3;

    # Modern cipher suite (forward secrecy preferred)
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/ssl/certs/ca-chain.pem;

    # HSTS
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    # Session resumption (reduces handshake overhead)
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    location / {
        proxy_pass http://backend:8080;
    }
}
```

---

## Debugging Scenario

### Problem: mTLS failing between services in Kubernetes — "certificate verify failed"

**Symptoms**:
- Service A cannot connect to Service B
- Error: `tls: failed to verify certificate: x509: certificate signed by unknown authority`
- Regular HTTP between the same services works fine

**Investigation**:

```bash
# Step 1: Is this Istio-managed mTLS or application mTLS?
kubectl get peerauthentication -A
# If in STRICT mode, all pods require mTLS

# Step 2: Check if both pods have sidecars injected
kubectl get pods -n production -o jsonpath='{.items[*].spec.containers[*].name}'
# Should see "istio-proxy" alongside app containers

# Step 3: Check if certs are being issued
kubectl exec -it service-a-pod -c istio-proxy -- \
  openssl s_client -connect service-b:8443 -showcerts 2>&1 | head -40

# Step 4: Inspect SVID (SPIFFE Verifiable Identity Document)
kubectl exec -it service-a-pod -c istio-proxy -- \
  openssl x509 -in /var/run/secrets/workload-spiffe-credentials/certificates.pem \
  -noout -text | grep -A5 "Subject Alternative Name"
# Should see: URI:spiffe://cluster.local/ns/production/sa/service-a

# Step 5: Check if PeerAuthentication is too strict
kubectl describe peerauthentication -n production

# Step 6: Check pilot-agent cert rotation
kubectl logs -n istio-system deployment/istiod | grep "cert"
```

**Root cause**: A new namespace was created without the `istio-injection: enabled` label. Service B was deployed without a sidecar. Its cert was self-signed (by the application itself), not by Istio's CA. Service A's sidecar rejected the unknown CA.

**Fix**:
```bash
kubectl label namespace production istio-injection=enabled
kubectl rollout restart deployment/service-b -n production
```

---

## Interview Questions

1. **What is the difference between TLS 1.2 and TLS 1.3 handshakes?**

   TLS 1.3: 1-RTT handshake (0-RTT for session resumption), mandates forward secrecy (ECDHE only), removed legacy cipher suites (RC4, DES, 3DES, RSA key exchange), encrypts more of the handshake including the server certificate.

2. **Explain what happens during a TLS handshake at a technical level.**

   ClientHello proposes versions and cipher suites; ServerHello selects; DH key exchange derives shared secret; server sends Certificate and Finished; client verifies chain and sends Finished; both sides use derived keys for symmetric encryption going forward.

3. **What is SNI and why does it matter for infrastructure?**

   Server Name Indication is a ClientHello extension identifying the target hostname. It enables virtual hosting of multiple TLS certs on one IP and allows L4 load balancers/proxies to route HTTPS by hostname without decryption. SNI is plaintext in TLS 1.2, visible to network observers.

4. **Explain forward secrecy and why it's important.**

   With ephemeral DH key exchange, each session uses a unique key pair. Compromising the server's private key does not allow decryption of past sessions. This is critical: even if traffic is recorded today, it cannot be decrypted later when the key is compromised.

5. **How does cert-manager work in Kubernetes?**

   cert-manager watches Certificate CRDs. When a Certificate resource is created, cert-manager determines the issuer (Let's Encrypt, Vault, self-signed), fulfills the ACME challenge or signs directly, stores the resulting key/cert in a Kubernetes Secret, and monitors expiry to trigger renewal before the `renewBefore` threshold.

6. **What is SPIFFE and how does Istio use it?**

   SPIFFE (Secure Production Identity Framework For Everyone) is a standard for workload identity via short-lived X.509 SVIDs with URI SANs: `spiffe://trust-domain/path`. Istio's CA (istiod) issues SPIFFE SVIDs to every sidecar based on the pod's ServiceAccount. This enables mTLS between any two services with cryptographic workload identity — no username/password needed.

7. **What is OCSP stapling and why is it preferred over traditional OCSP?**

   Traditional OCSP requires the client to make a real-time request to the CA for each TLS connection — adding latency and leaking browsing patterns to the CA. OCSP Stapling has the server periodically fetch and cache the OCSP response, then include ("staple") it in the TLS handshake. Eliminates extra round trip and privacy concern.

---

## Key Takeaways

- TLS 1.3 is 1-RTT, mandates forward secrecy, and is the current standard — prefer it over TLS 1.2
- Certificate chain validation requires: correct signatures, non-expired, non-revoked, SAN match
- mTLS provides mutual authentication — both sides prove identity via certificates
- SNI allows virtual TLS hosting and is the basis for L4/L7 HTTPS routing
- Service meshes (Istio) automate mTLS using SPIFFE SVIDs — zero application code changes
- cert-manager in Kubernetes automates the full certificate lifecycle — critical for preventing expiry incidents
- TLS termination location (LB vs. service) is an architectural tradeoff between observability, security, and performance
