# Linux Processes and Scheduling

## Overview

Linux process management and the CPU scheduler are central to understanding container resource isolation, performance tuning, and debugging runaway processes. In Kubernetes, CPU requests/limits map directly to Linux cgroups and the CFS (Completely Fair Scheduler). Knowing how the scheduler works explains why CPU throttling happens and how to tune it.

---

## Why It Matters

- **Kubernetes CPU limits** use cgroups CFS quotas — misconfigured limits cause latency spikes even when CPU isn't saturated
- **Process debugging** (strace, lsof, /proc filesystem) is essential for diagnosing container issues
- **OOM kills** in Kubernetes map to Linux kernel OOM killer behavior — understanding it explains why specific pods are killed
- **Init systems** (PID 1 in containers) have specific behaviors around signal handling and zombie processes

---

## Architecture Diagram

### Process Lifecycle

```
fork() / clone()
      │
      ▼
[TASK_RUNNING] ← on CPU or ready to run
      │
      ├─── sleep/block → [TASK_INTERRUPTIBLE] (waiting I/O, sleep)
      │                        │ woken by signal or I/O completion
      │                        └──────────────────────────────────┐
      │                                                            │
      ├─── wait for I/O → [TASK_UNINTERRUPTIBLE] (D state)         │
      │                        │ cannot be killed! kernel I/O     │
      │                        └──────────────────────────────────┘
      │
      ├─── exit() → [TASK_ZOMBIE] (Z state) → parent wait() → freed
      │
      └─── stopped → [TASK_STOPPED] (T state) (SIGSTOP, debugger)
```

### CFS and cgroups CPU Limit

```
CFS (Completely Fair Scheduler):
  - Tracks "virtual runtime" per process
  - Always schedules process with lowest vruntime
  - Implements fairness via red-black tree

cgroup CPU quota (Kubernetes limits):
  cpu.cfs_quota_us  = 100000  (100ms per period)
  cpu.cfs_period_us = 100000  (100ms period)
  → Process gets at most 100ms CPU per 100ms = 1 CPU

If limit = 0.1 CPU:
  quota = 10000, period = 100000
  → Process can only use 10ms of CPU per 100ms period
  → If process needs more: THROTTLED (waits for next period)
  → Appears as latency even when node has idle CPUs
```

---

## Deep Technical Explanation

### The /proc Filesystem

```bash
# Process information
cat /proc/<pid>/status          # Name, state, memory, uid, threads
cat /proc/<pid>/cmdline         # Command line (null-separated)
cat /proc/<pid>/environ         # Environment variables
cat /proc/<pid>/fd/             # Open file descriptors
cat /proc/<pid>/net/tcp         # TCP connections for this process
cat /proc/<pid>/maps            # Memory map (virtual address space)
cat /proc/<pid>/limits          # ulimit values
cat /proc/<pid>/cgroup          # Which cgroups the process belongs to

# System-wide
cat /proc/cpuinfo               # CPU information
cat /proc/meminfo               # Memory statistics
cat /proc/loadavg               # Load average (1, 5, 15 min)
cat /proc/interrupts            # Interrupt counts per CPU
cat /proc/net/sockstat          # Socket statistics
```

### cgroups v2 (Modern Linux, Kubernetes 1.25+)

```bash
# Find cgroup for a container
cat /proc/<pid>/cgroup
# Output: 0::/system.slice/containerd.service/kubepods/.../pod-uid/container-id

# CPU stats for a cgroup
cat /sys/fs/cgroup/kubepods/.../cpu.stat
# nr_periods: total scheduling periods
# nr_throttled: periods where process was throttled
# throttled_time: nanoseconds of throttle time (KEY METRIC)

# Memory stats
cat /sys/fs/cgroup/kubepods/.../memory.current
cat /sys/fs/cgroup/kubepods/.../memory.max
cat /sys/fs/cgroup/kubepods/.../memory.events  # oom kills
```

### CPU Throttling in Kubernetes

This is a critical concept. A pod can be throttled even when the node has spare CPU:

```bash
# Check throttling via /proc
cat /sys/fs/cgroup/kubepods/burstable/<pod>/<container>/cpu.stat
# If nr_throttled / nr_periods is high (>25%), reduce limits or increase them

# Check via kubectl
kubectl top pod my-pod  # Shows current CPU usage vs limit
kubectl describe pod my-pod | grep -A5 Limits

# Prometheus metric:
# container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total
```

**Fix**: Increase CPU limit OR set limit to a round number of CPUs. 500m (0.5 CPU) with bursty workloads causes more throttling than 1000m with same average load.

### Signal Handling in Containers

PID 1 in a container (the init process) has special signal handling:

```bash
# Kubernetes sends SIGTERM to PID 1 during pod termination
# Default: SIGTERM → terminationGracePeriodSeconds → SIGKILL

# Problem: If PID 1 is a shell script, it may not propagate SIGTERM to child
# Solution: Use exec to replace shell with your process
# BAD:  CMD ["sh", "-c", "node app.js"]  ← shell is PID 1, node is child
# GOOD: CMD ["node", "app.js"]           ← node is PID 1
# OR:   use tini as init system

# Check PID 1 in a container
kubectl exec my-pod -- ps aux | head -5
```

---

## Example Commands

```bash
# Process debugging
ps aux                          # all processes
ps auxf                         # forest (tree) view
top / htop                      # interactive, sorted by CPU
pgrep -a nginx                  # find processes by name with args

# strace — trace system calls
strace -p <pid>                 # attach to running process
strace -e trace=network <cmd>   # trace only network syscalls
strace -e trace=openat <cmd>    # trace only file opens
strace -c <cmd>                 # count syscalls, show summary

# lsof — open files/sockets
lsof -p <pid>                   # all open files for process
lsof -i :8080                   # what's listening on port 8080
lsof -i tcp                     # all TCP connections

# Process resource usage
/proc/<pid>/status | grep VmRSS # resident memory
/proc/<pid>/io                  # I/O bytes read/written

# perf — CPU profiling
perf top                        # live CPU flame graph
perf record -g -p <pid> -- sleep 30
perf report

# Signals
kill -SIGTERM <pid>             # graceful shutdown
kill -SIGKILL <pid>             # force kill (cannot be caught)
kill -SIGHUP <pid>              # reload config (for nginx/apache)
kill -SIGSTOP <pid>             # pause process
kill -SIGCONT <pid>             # resume paused process
```

---

## Debugging Scenario

### Problem: Pod keeps getting OOMKilled

```bash
# Step 1: Confirm OOMKill
kubectl describe pod my-pod | grep -i oom
# OOMKilled: true in container status

# Step 2: Check memory limits
kubectl describe pod my-pod | grep -A5 Limits

# Step 3: Check actual memory usage trend
kubectl top pod my-pod --containers

# Step 4: Look at kernel OOM messages on node
dmesg | grep -i oom
journalctl -k | grep -i "out of memory"
# Shows: which process was killed, how much memory it had

# Step 5: Profile memory usage in container
kubectl exec -it my-pod -- cat /proc/meminfo
kubectl exec -it my-pod -- cat /sys/fs/cgroup/memory/memory.stat

# Step 6: Identify memory leak
kubectl exec -it my-pod -- top -b -n1 | head -20
# If memory grows over time: memory leak
# If spikes during specific operations: request-time allocation
```

**Fix**: If genuinely needs more memory, increase limit. If memory leak: fix application. Set `requests = limits` for predictable scheduling (Guaranteed QoS class).

---

## Interview Questions

1. **Explain how Kubernetes CPU limits work at the Linux kernel level.** CPU limits use cgroups CFS quota: `cpu.cfs_quota_us / cpu.cfs_period_us`. A limit of 500m = 50ms per 100ms period. When the quota is exhausted within a period, the process is throttled (put to sleep) until the next period, even if other CPUs are idle.

2. **What is the Linux OOM killer and how does Kubernetes influence which pod gets killed?** When physical memory is exhausted, the kernel OOM killer selects a process to kill based on an OOM score. Kubernetes sets `oom_score_adj` based on pod QoS class: BestEffort (+1000, killed first), Burstable (proportional to usage vs request), Guaranteed (-998, protected).

3. **What's the problem with using a shell as PID 1 in a container?** Shell scripts typically don't forward signals to child processes. When Kubernetes sends SIGTERM to PID 1 (the shell), the shell may exit but the actual application (a child process) doesn't receive SIGTERM and continues running until SIGKILL timeout. Use `exec` in the CMD or use tini as an init process.

4. **What does the D (Uninterruptible Sleep) state mean for a process?** The process is waiting for I/O (disk, network, NFS) and cannot be killed by signals, including SIGKILL. It will only wake when the I/O completes or fails. Persistent D-state processes indicate stuck I/O (hung NFS mount, broken disk, stuck container storage driver).

---

## Key Takeaways

- CPU limits in Kubernetes use CFS quotas — throttling causes latency even on idle nodes
- `/proc/<pid>/` contains everything about a process — status, memory, file descriptors, cgroup membership
- OOM killer uses `oom_score_adj` — Kubernetes sets this based on QoS class (Guaranteed pods are protected)
- PID 1 in containers must handle SIGTERM correctly — use `exec` or tini
- `strace`, `lsof`, `perf`, and `/proc` are the debugging toolkit for process-level issues
- cgroup v2 is the modern standard — understand `cpu.stat` throttling metrics for performance analysis