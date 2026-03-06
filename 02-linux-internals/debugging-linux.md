# Debugging Linux Systems

## Overview

Systematic debugging is a core skill for platform engineers. When production issues arise, you need a structured methodology and familiarity with the right tools. This document covers the USE method (Utilization, Saturation, Errors) for performance analysis, the key debugging tools for Linux and Kubernetes, and worked examples of common production problems.

---

## Why It Matters

- Production incidents require fast, systematic diagnosis — ad-hoc poking wastes critical minutes
- Kubernetes adds layers of abstraction — you must know how to peel them back and debug at the OS level
- Security investigations require understanding what normal looks like so anomalies stand out
- Performance regressions require profiling at CPU, memory, disk, and network levels simultaneously

---

## Architecture Diagram

### Linux Observability Tool Map

```
Application Layer:
  strace, ltrace, gdb, language profilers (pprof, jstack, py-spy)

System Call Interface:
  strace, perf, eBPF/bpftrace

Kernel Subsystems:
  CPU:     perf, mpstat, top, pidstat
  Memory:  free, vmstat, smem, /proc/meminfo
  Disk:    iostat, iotop, blktrace, /proc/diskstats
  Network: tcpdump, ss, iftop, netstat, /proc/net/

Hardware:
  dmesg, IPMI/BMC tools, ethtool

Holistic:
  htop, dstat, glances, sysstat
```

### Brendan Gregg's USE Method

```
For every resource (CPU, memory, disk, network):
  U = Utilization:  % busy time
  S = Saturation:   queue length or wait time
  E = Errors:       error events

CPU:
  U: `mpstat` or `top` → %idle
  S: `vmstat` → r (run queue length)
  E: `dmesg` → CPU errors, MCE

Memory:
  U: `free` → used/total
  S: `vmstat` → si, so (swap in/out)
  E: `dmesg` → ECC errors, OOM kills

Disk:
  U: `iostat -x` → %util
  S: `iostat -x` → avgqu-sz (average queue size)
  E: `dmesg` → I/O errors

Network:
  U: `sar -n DEV` → rxkB/s vs interface capacity
  S: `ss -s` → backlog, retransmits
  E: `ip -s link` → rx_errors, tx_dropped
```

---

## Deep Technical Explanation

### perf — Linux Profiler

```bash
# CPU profiling — sample call stacks
perf top -g                          # live flame chart (interactive)
perf record -g -F 99 -p <pid> -- sleep 30  # record 30s
perf report -g "graph,0.5,caller"   # report with call graph

# Count specific events
perf stat -e cache-misses,cache-references,instructions,cycles ./program

# Trace specific function calls
perf trace -e syscalls:sys_enter_read -p <pid>

# Off-CPU profiling (time spent waiting)
perf record -e sched:sched_switch -a sleep 10
perf script | stackcollapse-perf.pl | flamegraph.pl > off-cpu.svg
```

### bpftrace / eBPF — Dynamic Tracing

```bash
# One-liners
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s\n", str(args->filename)); }'
bpftrace -e 'kretprobe:sys_read /pid == 1234/ { @bytes = hist(retval); }'
bpftrace -e 'tracepoint:net:net_dev_xmit { @bytes[comm] = sum(args->len); }'

# Count syscalls by process
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# Trace OOM kills
bpftrace -e 'kprobe:oom_kill_process { printf("OOM killed %s (%d)\n", comm, pid); }'

# Network latency histogram
bpftrace -e '
  kprobe:tcp_sendmsg { @start[tid] = nsecs; }
  kretprobe:tcp_sendmsg /@start[tid]/ {
    @latency_ns = hist(nsecs - @start[tid]);
    delete(@start[tid]);
  }'
```

### strace — System Call Tracer

```bash
# Attach to running process
strace -p <pid>

# Trace with timestamps
strace -T -tt -p <pid>           # -T = time in syscall, -tt = absolute time

# Filter to specific syscalls
strace -e trace=network <cmd>    # network syscalls only
strace -e trace=file <cmd>       # file-related syscalls
strace -e trace=signal <cmd>     # signal-related

# Count and summarize
strace -c <cmd>                  # summary table: calls, errors, time

# Trace with child processes
strace -f <cmd>                  # follow forks

# Decode file descriptors
strace -y <cmd>                  # annotate fd numbers with filenames

# Example: debug why app can't read a file
strace -e openat,read -p <pid>
# Look for ENOENT (file not found), EACCES (permission denied)
```

### iostat — Disk I/O Analysis

```bash
# Per-device extended stats, 1s interval
iostat -x 1

# Key metrics:
# r/s, w/s:      read/write operations per second (IOPS)
# rkB/s, wkB/s:  throughput (KB/s)
# r_await, w_await: average wait time per I/O (ms) — KEY METRIC
# %util:         % time device was busy (100% = saturated)
# avgqu-sz:      average I/O queue size (>1 = queuing)

# Per-process I/O
iotop -o                         # -o = only show active processes
pidstat -d 1                     # I/O stats per PID

# Block device tracing (detailed)
blktrace -d /dev/nvme0n1 -o trace
blkparse trace.blktrace.0 | head -50
```

---

## Example Commands: Comprehensive Debugging Workflow

### CPU Problem

```bash
# Step 1: Identify CPU saturation
top                         # r column in summary = run queue
vmstat 1 | head -20         # r = running+runnable processes
mpstat -P ALL 1             # per-CPU utilization

# Step 2: Find the guilty process
ps aux --sort=-%cpu | head -10
top (press 1 for per-CPU, P to sort by CPU)

# Step 3: Profile the process
perf top -p <pid>           # live, shows functions burning CPU
perf record -g -p <pid> -- sleep 10
perf report

# Step 4: Check if it's a kernel issue
perf top                    # without -p: system-wide
# If kernel functions appear: check for ksoftirqd, kworker (networking, I/O)
```

### Memory Problem

```bash
# Step 1: Identify memory pressure
free -h                     # check "available"
vmstat 1 | grep -v procs    # si/so > 0 = swap = memory pressure

# Step 2: Find high consumers
ps aux --sort=-%mem | head -10
smem -r -s rss -n 15        # proportional set size

# Step 3: Investigate specific process
cat /proc/<pid>/status | grep -E "VmRSS|VmSwap|VmPeak"
cat /proc/<pid>/smaps | awk '/^Pss/{pss+=$2} END {print pss/1024 "MB"}'

# Step 4: Check for leaks (watch growth over time)
watch -n5 'cat /proc/<pid>/status | grep VmRSS'
```

### Disk I/O Problem

```bash
# Step 1: Check for I/O saturation
iostat -x 1
# r_await or w_await > 20ms = slow disk
# %util near 100% = saturated

# Step 2: Find processes doing I/O
iotop -o                     # -o = only active
pidstat -d 1

# Step 3: Find which files
lsof -p <pid> | grep -v mem  # open files (non-memory-mapped)
# Or: watch what files are being opened
strace -p <pid> -e trace=openat

# Step 4: Check for I/O wait causing high load
vmstat 1 | awk '{print $16}'  # wa column = % CPU waiting for I/O
# If wa > 20%: I/O is causing slowdown
```

### Network Problem

```bash
# Step 1: Bandwidth utilization
sar -n DEV 1 5               # bytes in/out per interface
iftop -i eth0                # live per-connection bandwidth

# Step 2: Packet errors and drops
ip -s link show eth0
# RX: errors, dropped, overrun (NIC ring buffer overflow)
# TX: errors, dropped (usually output queue full)

# Step 3: TCP retransmits (packet loss indicator)
ss -s | grep retrans
netstat -s | grep retransmit
cat /proc/net/snmp | grep Tcp

# Step 4: Capture and analyze
tcpdump -i eth0 -nn -w /tmp/cap.pcap host 10.0.1.5
# Then analyze: tcpdump -r /tmp/cap.pcap -nn
# Or: Wireshark

# Step 5: Latency analysis
ping -c 100 target            # packet loss and latency
mtr --report --report-cycles=100 target  # per-hop latency
```

---

## Debugging Scenario

### Problem: Node appears slow, not obviously saturated

**Symptoms**: Service latency increased 3x. `top` shows CPU idle at 60%. Disk and network look fine.

```bash
# Step 1: Check iowait (CPU waiting for I/O)
vmstat 1 10
# wa column: if > 20%, I/O is the bottleneck despite apparent idleness

# Step 2: Check if wa is from disk
iostat -x 1
# r_await/w_await spiked? %util near 100%?

# Step 3: Check if wa is from network I/O (NFS, remote storage)
nfsiostat 1  # if using NFS mounts
# OR: strace on slow process
strace -T -e trace=read,write -p <pid>
# Look for reads/writes taking > 100ms

# Step 4: Check for lock contention (CPU runnable but not running)
perf sched record -- sleep 10
perf sched latency --sort max
# Shows scheduling latency — processes ready to run but waiting for CPU

# Step 5: Check for memory swap causing slowness
vmstat 1
# si/so > 0: swapping to disk = extreme slowness

# Step 6: Check NUMA topology (multi-socket servers)
numastat -p <pid>
# High numa_miss = process accessing remote NUMA node memory (2x latency)
numactl --cpunodebind=0 --membind=0 <cmd>  # Pin to local NUMA node
```

**Root cause**: VM was on a noisy neighbor on the hypervisor. The underlying physical disk was shared with other VMs doing heavy I/O. `%iowait` was 35% despite appearing CPU-idle — threads were blocked waiting for disk reads.

**Fix**: Move to an EBS io2 volume with dedicated IOPS, or move the workload to a different instance.

---

## Interview Questions

1. **Walk me through your methodology for debugging a slow service.** Start with the USE method across all resources. Check CPU (utilization + run queue), memory (free/available, swap), disk (iowait, r_await, %util), network (bandwidth, retransmits, packet drops). Identify the bottleneck resource, then drill into which process/syscall is causing it using perf, strace, iotop, tcpdump as appropriate.

2. **A process shows high CPU in `top` but `perf top` shows no obvious hot function. What next?** Check if it's kernel time vs user time (`%sys` high in top). Profile with `perf top -g` to see the full call graph including kernel. Check for IPI (inter-processor interrupts) storms. Check for context switching (`vmstat` → `cs` column). The process might be spending time in syscalls — use `strace -c` to see which syscalls dominate.

3. **What is %iowait and what does it mean?** `%iowait` is the percentage of time the CPU is idle while there are outstanding I/O requests. It does NOT mean the CPU is busy — it's idle, but waiting. High iowait indicates I/O is the bottleneck. The CPU could accept more work, but processes are blocked waiting for disk or network I/O to complete.

4. **How do you debug a process in D (Uninterruptible Sleep) state?** `cat /proc/<pid>/wchan` shows the kernel function the process is waiting in. `strace -p <pid>` may show the blocking syscall. Check `dmesg` for NFS timeouts, disk I/O errors. Check `ls -la /proc/<pid>/fd` for the file descriptor it's blocking on. D-state processes cannot be killed — the I/O must complete or the system must be rebooted.

5. **What is eBPF and when would you use bpftrace vs strace?** eBPF runs programs safely in the kernel. `strace` uses ptrace, which stops the process for every syscall — huge overhead (10-100x slowdown), not safe for production. `bpftrace` attaches eBPF probes to kernel functions or tracepoints with minimal overhead (<5%), safe for production use. Use strace for development/staging debugging; bpftrace for production investigation.

---

## Key Takeaways

- Use the USE method: Utilization, Saturation, Errors — for every resource, for every incident
- `top` gives a quick overview; `perf`, `strace`, `bpftrace` give deep answers
- iowait = CPU idle but I/O outstanding — the bottleneck is disk or network, not CPU
- D-state processes are waiting for kernel I/O — cannot be killed, must resolve the I/O
- eBPF tools (bpftrace, Cilium, Falco) provide production-safe dynamic tracing with minimal overhead
- Always check the output of `dmesg` early in debugging — kernel errors appear there first