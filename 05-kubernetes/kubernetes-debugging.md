# Kubernetes Debugging

## Overview

Debugging Kubernetes issues requires a systematic approach: start with the symptom, identify the layer where the failure occurs, and use the appropriate tools. Issues in Kubernetes span multiple layers — application, pod, service, node, control plane — and each has different debugging tools and approaches.

---

## The Kubernetes Debugging Ladder

```
Symptom: "My service isn't working"
     │
     ├── Step 1: Check the Service
     │     kubectl get svc, kubectl describe svc, kubectl get endpoints
     │
     ├── Step 2: Check the Pods
     │     kubectl get pods, kubectl describe pod, kubectl logs
     │
     ├── Step 3: Check Deployments/ReplicaSets
     │     kubectl describe deployment, kubectl rollout status
     │
     ├── Step 4: Check the Node
     │     kubectl describe node, kubectl top node
     │
     └── Step 5: Check the Control Plane
           kubectl get componentstatuses, etcd health
```

---

## Essential Debug Commands

```bash
# Pod status and details
kubectl get pods -A -o wide                          # All pods, all namespaces, with node
kubectl describe pod <name> -n <ns>                  # Full pod spec, conditions, events
kubectl logs <pod> -n <ns>                           # Current container logs
kubectl logs <pod> -n <ns> --previous               # Crashed container logs
kubectl logs <pod> -n <ns> -c <container>           # Specific container in pod
kubectl logs <pod> -n <ns> --follow --tail=100      # Stream last 100 lines

# Execute commands in pods
kubectl exec -it <pod> -n <ns> -- /bin/sh           # Interactive shell
kubectl exec -it <pod> -n <ns> -c <container> -- bash  # Specific container
kubectl exec <pod> -- env | grep DB                  # Check env vars

# Resource inspection
kubectl get events -n <ns> --sort-by='.lastTimestamp'  # Recent events
kubectl top pods -n <ns> --containers               # CPU/memory usage
kubectl top nodes                                    # Node resource usage

# Service and networking
kubectl get svc -n <ns> -o wide
kubectl get endpoints <svc> -n <ns>                 # Actual pod IPs behind service
kubectl get endpointslices -n <ns>

# Rollout management
kubectl rollout status deployment/<name> -n <ns>
kubectl rollout history deployment/<name> -n <ns>
kubectl rollout undo deployment/<name> -n <ns>      # Roll back
kubectl rollout undo deployment/<name> --to-revision=3

# Advanced
kubectl get pod <name> -o yaml                      # Full YAML including status
kubectl get pod <name> -o jsonpath='{.status.conditions}'
kubectl alpha debug <pod> -it --image=busybox      # Ephemeral debug container

# Node debugging
kubectl debug node/<node-name> -it --image=nicolaka/netshoot
```

---

## Common Failure Scenarios

### Scenario 1: Pod Stuck in Pending

```bash
kubectl describe pod stuck-pod | grep -A20 Events
# Events section shows the reason:

# "0/3 nodes are available: 3 Insufficient memory"
# → Increase node resources, or reduce pod memory request

# "0/3 nodes are available: 3 node(s) didn't match node selector"
# → Fix nodeSelector or node labels
kubectl get nodes --show-labels | grep <required-label>

# "0/3 nodes are available: 3 node(s) had taint {dedicated: gpu}"
# → Add toleration to pod spec
kubectl describe node <node> | grep Taint

# "PersistentVolumeClaim is not bound"
kubectl get pvc -n <ns>
kubectl describe pvc <name>
# → Check StorageClass, PV availability, AccessMode compatibility
```

### Scenario 2: Pod OOMKilled

```bash
kubectl describe pod <name> | grep -A5 "Last State"
# Last State: Terminated
#   Reason: OOMKilled
#   Exit Code: 137

# Check current vs limit
kubectl top pod <name> --containers
kubectl describe pod <name> | grep -A10 "Limits\|Requests"

# Check memory.events on node (if you can SSH)
cat /sys/fs/cgroup/kubepods/burstable/<pod-uid>/<container-id>/memory.events

# Fix: Increase memory limit
# OR: Profile the application for memory leaks
```

### Scenario 3: ImagePullBackOff

```bash
kubectl describe pod <name> | grep -A10 Events
# Failed to pull image: ... no such host
# → DNS resolution failing for registry

# Failed to pull image: ... unauthorized: authentication required  
# → Missing imagePullSecret or ECR authentication

# For ECR:
kubectl get secret ecr-registry-key -n <ns>
# If missing:
kubectl create secret docker-registry ecr-registry-key \
  --docker-server=<account>.dkr.ecr.<region>.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password)
```

### Scenario 4: Service Not Routing Traffic

```bash
# Check 1: Does the service have endpoints?
kubectl get endpoints my-service -n production
# NAME         ENDPOINTS              AGE
# my-service   10.244.1.15:8080,...   5d
# If "<none>": no pods match the selector

# Check 2: Do pod labels match service selector?
kubectl get pods -n production --show-labels
kubectl get svc my-service -n production -o yaml | grep selector

# Check 3: Are pods ready?
kubectl get pods -n production
# Must show READY 1/1, not 0/1

# Check 4: Test the endpoint directly (bypass service)
kubectl exec -it debug-pod -- curl http://10.244.1.15:8080/health

# Check 5: Test via ClusterIP
kubectl exec -it debug-pod -- curl http://10.96.50.100:8080/health

# Check 6: DNS resolution
kubectl exec -it debug-pod -- nslookup my-service.production.svc.cluster.local
```

### Scenario 5: Ingress Not Working

```bash
# Check ingress controller pods
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller | tail -50

# Check ingress resource
kubectl describe ingress my-ingress -n production
# Look for: "No endpoints for service" warnings

# Check ingress class
kubectl get ingressclass
kubectl describe ingress my-ingress | grep "ingress.class\|ingressClassName"

# Verify backend service exists and has endpoints
kubectl get svc api-svc -n production
kubectl get endpoints api-svc -n production

# Test directly to ingress controller pod
INGRESS_POD=$(kubectl get pods -n ingress-nginx -o name | head -1)
kubectl exec -it -n ingress-nginx $INGRESS_POD -- \
  curl -H "Host: api.example.com" http://localhost/health
```

### Scenario 6: Node NotReady

```bash
# Check node conditions
kubectl describe node problem-node | grep -A20 Conditions

# Conditions:
#   MemoryPressure   True  → disk fill or memory exhaustion
#   DiskPressure     True  → /var/lib/kubelet or /var/lib/containerd full
#   PIDPressure      True  → too many processes (fork bomb, zombie proc accumulation)
#   Ready            False → kubelet lost contact with API server

# SSH to the node
journalctl -u kubelet -f --since "10 minutes ago"
# Common errors:
# "PLEG is not healthy" → container runtime issue
# "node lease expired" → network to API server broken
# "failed to garbage collect required amount" → disk full

# Check disk
df -h /var/lib/containerd
# If full: crictl rmi --prune (remove unused images)

# Check container runtime
systemctl status containerd
crictl ps
```

---

## Debugging Tools Reference

```bash
# Ephemeral debug container (Kubernetes 1.23+)
kubectl debug -it my-pod --image=nicolaka/netshoot --target=app-container
# Shares the pid namespace of target container

# Node debug container
kubectl debug node/node-name -it --image=ubuntu
# Gets host filesystem mounted at /host

# Port forward to test service locally
kubectl port-forward svc/my-service 8080:8080 -n production
curl http://localhost:8080/health

# Port forward to pod directly
kubectl port-forward pod/my-pod 8080:8080 -n production

# Copy files to/from pod
kubectl cp my-pod:/app/logs/error.log ./error.log
kubectl cp ./config.yaml my-pod:/app/config.yaml

# Watch events in real time
kubectl get events -n production -w

# Patch a resource (e.g., scale down immediately)
kubectl patch deployment my-app -p '{"spec":{"replicas":0}}'
```

---

## Interview Questions

1. **A deployment is not rolling out. How do you debug it?** Check `kubectl rollout status` for the current state. `kubectl describe deployment` shows reason for stuck rollout. Common causes: new pods failing readiness (check `kubectl logs --previous`), PDB blocking (not enough ready pods), resource constraints on new pods (describe pod for events), image pull failure.

2. **A service has no endpoints. What does that mean and how do you fix it?** No endpoints means no pods matching the service's label selector are in Ready state. Check: do pods exist with matching labels? Are they Ready? Do the pod labels exactly match the service selector (typos are common)? Is the readinessProbe passing? Fix the failing readinessProbe or correct the label mismatch.

3. **How do you roll back a failed deployment?** `kubectl rollout undo deployment/my-app` rolls back to the previous revision. `kubectl rollout undo deployment/my-app --to-revision=3` goes to a specific revision. `kubectl rollout history deployment/my-app` shows available revisions with change-cause annotations. For faster recovery, enable `deployment.spec.revisionHistoryLimit` (default 10).

4. **What is the difference between kubectl describe and kubectl get -o yaml?** `kubectl describe` provides a human-readable summary with interpreted fields, events, and conditions — good for debugging. `kubectl get -o yaml` shows the raw resource spec and status as stored in etcd — good for scripting, diffing, or seeing all fields. Use describe for interactive debugging; use `-o yaml` for automation and detailed status.

5. **How would you debug a performance issue in a Kubernetes cluster?** `kubectl top nodes` and `kubectl top pods --containers` for current resource usage. Check HPA status (`kubectl get hpa`). Check for throttled pods via Prometheus `container_cpu_cfs_throttled_periods_total`. Check for OOMKills. Check node-level disk/network/CPU with `kubectl debug node`. Check control plane latency via `kubectl get --raw /metrics`.

---

## Key Takeaways

- Debugging follows the same ladder every time: symptom → service → pods → node → control plane
- `kubectl describe` events section reveals 90% of scheduling and pod startup failures
- `--previous` flag on `kubectl logs` is how you see logs from a crashed container
- Ephemeral debug containers let you attach network/debugging tools to a running pod's namespace
- Always check endpoints first when a service isn't routing — missing endpoints = pod selector mismatch or pods not Ready
- Port-forward is the fastest way to test a service locally without exposing it externally
