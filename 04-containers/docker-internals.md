# Docker Internals

## Overview

Docker is a platform for building, shipping, and running containers. Understanding Docker's internals — how images are built and layered, how containers are isolated using Linux namespaces and cgroups, how the container runtime works, and how images are stored and distributed — is essential for building efficient, secure containerized workloads.

---

## Why It Matters

- Container image size directly affects pull time, storage cost, and attack surface
- Understanding namespaces and cgroups explains how container isolation works and what can leak between containers
- Dockerfile anti-patterns create security vulnerabilities and bloated images deployed at scale
- The OCI (Open Container Initiative) standard means your Dockerfiles build with containerd, Podman, or Buildah — not just Docker

---

## Architecture Diagram

### Docker Architecture

```
docker CLI
     │ REST API
     ▼
dockerd (daemon)
     │ gRPC (CRI if Kubernetes)
     ▼
containerd
     │ OCI runtime spec
     ▼
runc (or kata-containers, gVisor)
     │
     ▼
Linux Kernel: namespaces + cgroups + seccomp + capabilities
```

### Container Image Layers

```
Image: my-api:v2
┌─────────────────────────────────────────┐ Layer 5 (RW): Running container
├─────────────────────────────────────────┤ Layer 4: COPY app/ /app (your code)
├─────────────────────────────────────────┤ Layer 3: RUN pip install -r req.txt
├─────────────────────────────────────────┤ Layer 2: COPY requirements.txt /app/
├─────────────────────────────────────────┤ Layer 1: FROM python:3.11-slim

Each layer: content-addressed (SHA256 hash)
Layers are shared across images (cache)
Only writable layer is per-container (overlay filesystem)
```

---

## Deep Technical Explanation

### Linux Primitives Behind Containers

**Namespaces**: Isolate specific global resources per process group:
- `pid`: Process IDs (container sees its processes starting from PID 1)
- `net`: Network interfaces, routing, firewall rules
- `mnt`: Mount points and filesystem views
- `uts`: Hostname and domain name
- `ipc`: Inter-process communication (shared memory, semaphores)
- `user`: UID/GID mapping (container UID 0 ≠ host UID 0)
- `cgroup`: Control group root

**cgroups**: Resource limits per process group:
- `cpu`: CPU shares, quotas, periods
- `memory`: Memory limits, OOM behavior
- `blkio`: Block device I/O limits
- `pids`: Maximum number of processes
- `net_cls`/`net_prio`: Network classification

**Union Filesystem (OverlayFS)**:
```
Container View (merged):
  /         ← upperdir (writable container layer)
  /usr      ← lowerdir (read-only image layers)
  /app      ← lowerdir (your code layer)

Host:
  /var/lib/docker/overlay2/<layer-id>/diff/  ← each layer stored separately
```

### Dockerfile Best Practices

```dockerfile
# BAD: Large, insecure, slow
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 pip nodejs npm curl wget git
COPY . /app
RUN pip install -r /app/requirements.txt
CMD python3 /app/app.py

# GOOD: Multi-stage, minimal, secure
# Stage 1: Build dependencies
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
# Install to user-local directory (avoids root install)
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2: Runtime (minimal image)
FROM python:3.11-slim AS runtime
# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Copy only installed packages and app code
COPY --from=builder /root/.local /home/appuser/.local
COPY --chown=appuser:appuser app/ ./app/

# Run as non-root
USER appuser

# Explicit port
EXPOSE 8080

# Use exec form (not shell form) — PID 1 gets signals
CMD ["python3", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

**Layer caching optimization**:
```dockerfile
# Copy dependency files FIRST (rarely change)
# Then copy source code (changes frequently)
# This way: pip install is cached if requirements.txt unchanged

COPY requirements.txt .       # cache invalidated only if this changes
RUN pip install -r requirements.txt  # expensive: only re-runs if above changes
COPY src/ .                   # cache invalidated on every code change (fine)
```

### Image Security

```bash
# Scan image for vulnerabilities
docker scout cves my-image:latest
# OR
trivy image my-image:latest
grype my-image:latest

# Inspect image metadata
docker inspect my-image:latest
docker history my-image:latest  # see all layers and sizes

# Check for secrets in image layers (bad: never bake secrets into images)
# Detect: docker history --no-trunc shows RUN commands; secrets visible in history
# Prevention: use BuildKit secrets or multi-stage builds

# Build with Docker BuildKit (enables secrets, cache mounts, etc.)
DOCKER_BUILDKIT=1 docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t my-image .

# In Dockerfile:
# RUN --mount=type=secret,id=npmrc cat /run/secrets/npmrc
```

### Container Runtime Security

```bash
# Run with dropped capabilities (principle of least privilege)
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \  # Only if binding port < 1024
  --read-only \                  # Read-only root filesystem
  --tmpfs /tmp:size=100m \       # Writable tmpfs only for /tmp
  --no-new-privileges \          # Prevent privilege escalation
  --user 1000:1000 \             # Run as non-root
  --security-opt seccomp=seccomp-profile.json \
  my-image:latest

# Kubernetes equivalent:
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

---

## Example Commands

```bash
# Build
docker build -t my-app:v1.0.0 .
docker build --no-cache -t my-app:latest .  # Force rebuild all layers
docker buildx build --platform linux/amd64,linux/arm64 -t my-app:latest --push .

# Inspect
docker images                          # List images with size
docker image inspect my-app:v1.0.0    # Full metadata
docker history my-app:v1.0.0          # Layer history
docker diff <container-id>            # Files changed in running container

# Container operations
docker run -d --name api -p 8080:8080 my-app:v1.0.0
docker exec -it api /bin/sh           # Shell in running container
docker logs api --follow --tail=100   # Stream logs
docker stats api                      # Live resource usage (CPU/mem)
docker top api                        # Processes inside container

# Registry
docker tag my-app:v1.0.0 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0.0
aws ecr get-login-password | docker login --username AWS --password-stdin <registry>
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.0.0

# Cleanup
docker system prune -a --volumes      # Remove all unused images, containers, volumes
docker image prune -f --filter "until=24h"  # Remove images older than 24h
```

---

## Debugging Scenario

### Problem: Container exits immediately with code 1

```bash
# Step 1: Check exit code and logs
docker logs my-container
docker inspect my-container --format='{{.State.ExitCode}}'

# Step 2: Run interactively to debug
docker run -it --entrypoint /bin/sh my-image:latest
# Then manually run the CMD to see the error

# Step 3: Check if it's a PID 1 signal issue
# Replace CMD with a shell to keep it alive
docker run -it my-image:latest /bin/sh -c "while true; do sleep 1; done"
# Then exec in and run the app manually

# Step 4: Check environment variables
docker run --env-file .env my-image:latest

# Step 5: Filesystem permissions
docker run my-image:latest ls -la /app
# Are files owned by the right user?
```

---

## Interview Questions

1. **What is the difference between CMD and ENTRYPOINT in a Dockerfile?** ENTRYPOINT defines the executable that always runs. CMD provides default arguments to ENTRYPOINT (or the command if ENTRYPOINT isn't set). Use ENTRYPOINT for the main executable, CMD for default arguments. Shell form (`CMD command`) runs via `/bin/sh -c` (shell is PID 1, not your app). Exec form (`CMD ["command"]`) makes your process PID 1 — preferred for signal handling.

2. **How do Docker image layers work and why do they matter?** Each Dockerfile instruction creates a read-only layer. Layers are content-addressed and shared across images. When you change a line in the Dockerfile, all subsequent layers are invalidated (cache miss). Order instructions from least-to-most-frequently-changing for maximum cache efficiency. Each `RUN` command is one layer — combine related commands with `&&` to reduce layer count.

3. **What Linux primitives implement container isolation?** Namespaces isolate global resources per container: pid (process IDs), net (network stack), mnt (filesystem), uts (hostname), ipc (IPC), user (UID mapping). cgroups limit and account for resource usage: CPU, memory, pids, blkio. Together they provide isolation without full virtualization overhead.

4. **What is a multi-stage build and why use it?** Multi-stage builds use multiple FROM instructions in one Dockerfile. Earlier stages compile/build; the final stage copies only the artifacts needed to run. Benefits: final image has no build tools (smaller attack surface, smaller size), secrets used during build don't appear in final image, build caching is more granular. Essential for compiled languages (Go, Rust, Java).

5. **Explain the security risks of running containers as root.** Root inside a container typically maps to root on the host if user namespaces aren't enabled. A container escape vulnerability (e.g., runc CVE) combined with root inside the container = root on the host node = cluster compromise. Always run as non-root user, use `readOnlyRootFilesystem`, drop all capabilities, and use seccomp profiles.

---

## Key Takeaways

- Containers = Linux namespaces (isolation) + cgroups (limits) + OverlayFS (layers) — not magic
- Layer ordering matters for cache efficiency: stable layers first, volatile layers last
- Multi-stage builds are mandatory for production images — separate build environment from runtime
- Never run as root in containers — use `USER`, `--cap-drop ALL`, `--no-new-privileges`, `readOnlyRootFilesystem`
- Use exec form CMD/ENTRYPOINT to ensure your process is PID 1 and receives signals properly
- Scan images for vulnerabilities (Trivy, Grype) as part of CI/CD pipeline — not as an afterthought