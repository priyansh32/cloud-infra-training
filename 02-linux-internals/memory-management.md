# Linux Memory Management

## Overview

Linux memory management — virtual memory, page tables, the page cache, swap, huge pages, and cgroup memory limits — directly affects the performance and stability of every service you run. Container memory limits, OOM kills, and Java heap sizing debates all root back to Linux memory internals.

---

## Why It Matters

- **Container memory limits** are cgroup-enforced — understanding RSS vs cache vs shared memory explains why `docker stats` doesn't match what you think
- **Java/JVM workloads** have notoriously complex memory footprints — heap + metaspace + off-heap + code cache all count against the container limit
- **Huge pages** dramatically improve TLB efficiency for memory-intensive workloads (databases, ML)
- **OOM kills** in production are almost always preventable with correct sizing and monitoring

---

## Architecture Diagram

### Virtual Memory Layout

```
Process Virtual Address Space (64-bit):
┌──────────────────────────────────────────┐ High address
│  Kernel space (not accessible to user)  │
├──────────────────────────────────────────┤
│  Stack (grows downward)                 │
│  ↓                                      │
│  ...                                    │
│  ↑                                      │
│  Heap (grows upward, via brk/mmap)      │
├──────────────────────────────────────────┤
│  BSS (zero-initialized global data)     │
│  Data (initialized global data)         │
│  Text (executable code)                 │
└──────────────────────────────────────────┘ Low address (0x0)

Page Table:
Virtual Page Number → Physical Page Frame
(managed by kernel, hardware TLB caches mappings)
```

### Memory Terminology Cheat Sheet

```
VSZ (Virtual Size):   All virtual address space reserved. Meaningless for sizing.
RSS (Resident Set):   Physical pages currently in RAM. Includes shared libs.
PSS (Proportional):   RSS but shared pages counted proportionally. Best single metric.
USS (Unique):         Pages used exclusively by this process. Private memory only.

Page Cache:           Disk data cached in RAM. Freed under memory pressure.
Buffers:              Kernel buffers for I/O.
Available:            free + reclaimable page cache. NOT just "free".

Container memory.current = RSS + page cache used by container
Container memory limit applies to RSS + page cache
```

---

## Deep Technical Explanation

### Page Cache

The Linux page cache stores recently-read file data in RAM. Benefits:
- Read: served from RAM if page is cached (no disk I/O)
- Write: written to cache first (write-back), flushed asynchronously
- `mmap` files: shared libraries loaded via mmap are shared between processes

This means on a server with 32GB RAM and 24GB "used", the actual available memory for workloads is likely closer to 30GB (24GB includes 18GB of reclaimable page cache).

```bash
free -h
# Output:
#              total  used  free  shared  buff/cache  available
# Mem:           31G   8G    2G     1G       21G         22G
# "available" includes reclaimable cache
# Don't alarm if "free" is near 0 — Linux uses all RAM for cache

# Detailed breakdown
cat /proc/meminfo | grep -E "MemFree|MemAvailable|Cached|Buffers|Slab"
```

### cgroup Memory Limits

```bash
# cgroup v2 memory control
cat /sys/fs/cgroup/kubepods/.../memory.max       # hard limit (OOM kill)
cat /sys/fs/cgroup/kubepods/.../memory.high      # soft limit (throttle)
cat /sys/fs/cgroup/kubepods/.../memory.current   # current usage

# Memory events (see if limits are being hit)
cat /sys/fs/cgroup/kubepods/.../memory.events
# high: number of times soft limit was exceeded
# max: number of times hard limit was hit (OOM events)
# oom_kill: number of processes killed by OOM killer

# Container memory breakdown
cat /sys/fs/cgroup/kubepods/.../memory.stat
# anon: anonymous pages (heap, stack) — RSS
# file: page cache used by this cgroup
# slab: kernel slab allocations (socket buffers, inode cache)
```

### Java in Containers: The Classic Problem

Java's default heap sizing uses system memory, not cgroup limits. Pre-Java 11, the JVM might allocate a 24GB heap on a 32GB node but the container limit is 8GB → immediate OOM kill.

```dockerfile
# WRONG: JVM uses host memory, not container limit
FROM eclipse-temurin:17
CMD ["java", "-jar", "app.jar"]

# CORRECT: Use container-aware flags
FROM eclipse-temurin:17
CMD ["java", \
     "-XX:+UseContainerSupport", \        # Java 10+, respects cgroup limits
     "-XX:MaxRAMPercentage=75.0", \        # Use 75% of cgroup limit for heap
     "-XX:+ExitOnOutOfMemoryError", \      # Die cleanly instead of thrashing
     "-jar", "app.jar"]
```

### Huge Pages

Standard page size is 4KB. A 1GB memory region requires 262,144 TLB entries. TLB misses are expensive.

Huge pages (2MB or 1GB) reduce TLB pressure dramatically:
- 1GB mapped with 2MB pages: 512 entries (vs 262,144)
- Database workloads (PostgreSQL, Redis) see 10-30% performance improvement

```bash
# Check huge page support
cat /proc/meminfo | grep Huge
grep -r '' /sys/kernel/mm/hugepages/

# Configure huge pages (2MB)
echo 1024 > /proc/sys/vm/nr_hugepages  # 1024 × 2MB = 2GB

# Persistent: /etc/sysctl.d/99-hugepages.conf
vm.nr_hugepages = 1024

# Kubernetes: request huge pages
resources:
  requests:
    hugepages-2Mi: 512Mi
    memory: 1Gi
  limits:
    hugepages-2Mi: 512Mi
    memory: 1Gi
```

---

## Example Commands

```bash
# Memory analysis
free -h                          # Human readable overview
vmstat 1 5                       # Virtual memory stats (si/so = swap in/out)
cat /proc/meminfo                # Detailed memory breakdown

# Per-process memory
ps aux --sort=-%mem | head -20   # Top memory consumers
cat /proc/<pid>/status | grep Vm # VmRSS, VmSwap, VmSize
smem -r -s rss                   # Shows PSS per process (must install smem)

# Page cache analysis
fincore <filename>               # Which pages of a file are cached
pcstat <filename>                # Cache stats for file

# Memory pressure monitoring
sar -r 1 5                       # Memory stats with sar
dstat -m                         # Live memory stats

# OOM investigation
dmesg | grep -i "out of memory"
dmesg | grep -i "oom"
journalctl -k --since "1 hour ago" | grep -i oom
```

---

## Debugging Scenario

### Problem: Container gets OOMKilled despite memory usage looking normal

```bash
# Step 1: Check what memory.current shows (includes page cache)
cat /sys/fs/cgroup/.../memory.current
# Example: 2048MB current, limit 2048MB → OOM imminent

# Step 2: Break down the usage
cat /sys/fs/cgroup/.../memory.stat
# anon: 800MB  ← actual heap/stack (RSS)
# file: 1200MB ← page cache (e.g., app reading large files or mmap'd jars)
# Total: 2000MB close to 2048MB limit

# Step 3: The problem: Java application mmap's jar files
# Those pages count against the cgroup memory limit
# App thinks it's using 800MB RSS but cgroup sees 2GB

# Fix option A: Increase memory limit to account for page cache
# Fix option B: Set vm.drop_caches on the host (temporary)
echo 1 > /proc/sys/vm/drop_caches  # drop page cache

# Fix option C: JVM flag to reduce code cache
-XX:ReservedCodeCacheSize=256m  # reduce from 1GB default

# Fix option D: Use -Xshare:on (class data sharing) to reduce mmap'd class files
```

---

## Interview Questions

1. **What is the difference between RSS and available memory?** RSS is the physical pages currently mapped into a process. "Available" in `free -h` includes both free pages and reclaimable page cache. A server with 2GB free and 20GB cache has ~22GB available — Linux will evict page cache under pressure.

2. **How do cgroup memory limits affect containerized Java applications?** cgroup limits count RSS + page cache. Java's heap + metaspace + code cache + mmap'd jar files can exceed what you expect. Use `-XX:+UseContainerSupport` and `-XX:MaxRAMPercentage` to let JVM read cgroup limits, and set limits 25-30% higher than max heap to account for non-heap memory.

3. **What are huge pages and when do you need them?** Huge pages (2MB) reduce TLB miss rate for large memory workloads. With standard 4KB pages, each TLB entry covers 4KB — 1GB of heap needs 256K TLB entries. With 2MB huge pages, only 512 entries needed. Databases (PostgreSQL, Redis, MongoDB) and ML workloads benefit significantly.

4. **Why does swap matter (or not) for containerized workloads?** Swap allows memory overcommit by paging cold memory to disk. For containers, swap is generally undesirable: latency spikes when swapped pages are accessed, hard to reason about memory limits. Most Kubernetes nodes disable swap (`swapoff -a`). Kubernetes 1.28+ adds experimental swap support for specific use cases.

---

## Key Takeaways

- "Free" memory ≈ 0 is normal — Linux uses all RAM for page cache; use "available" for sizing
- cgroup `memory.current` includes page cache — not just application heap
- Java in containers requires `-XX:+UseContainerSupport` to respect cgroup limits
- Huge pages reduce TLB pressure for memory-intensive workloads — critical for database performance
- OOM kills are diagnosable via `dmesg`, cgroup `memory.events`, and `memory.stat`
- Watch for D-state processes during OOM events — they're waiting for I/O, can't be killed