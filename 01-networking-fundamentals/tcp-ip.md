# TCP/IP Stack

## Overview

The TCP/IP protocol suite is the foundational communication model for the modern internet and virtually every networked system you will operate. As a cloud infrastructure engineer, your understanding of TCP/IP must go beyond "packets travel over the network" — you need to reason about connection lifecycle, congestion, retransmission, and how OS-level TCP settings affect the performance of high-throughput services.

---

## Why It Matters in Cloud Infrastructure

- **Load balancers** operate at L4 (TCP) or L7 (HTTP). Misunderstanding TCP keepalive vs HTTP keepalive causes connection pool exhaustion.
- **Kubernetes Services** route traffic using iptables or eBPF rules that manipulate TCP/IP headers.
- **Security groups and NACLs** are stateful/stateless packet filters — understanding TCP state machines is required to configure them correctly.
- **Performance tuning** of high-throughput microservices requires TCP buffer sizes, TIME_WAIT behavior, and SYN queue understanding.

---

## Architecture Diagram

### The TCP/IP Layer Model

```
Application Layer (HTTP, gRPC, DNS, TLS)
        |
        v
Transport Layer (TCP / UDP)
        |
        v
Network Layer (IP, ICMP, routing)
        |
        v
Data Link Layer (Ethernet, ARP)
        |
        v
Physical Layer (cable, fiber, wireless)
```

### TCP Three-Way Handshake

```
Client                          Server
  |                               |
  |------- SYN (seq=x) --------->|
  |                               |
  |<------ SYN-ACK (seq=y, ack=x+1) --|
  |                               |
  |------- ACK (ack=y+1) ------->|
  |                               |
  |<=== DATA TRANSFER BEGINS ===>|
```

### TCP Four-Way Teardown

```
Active Closer                 Passive Closer
     |                              |
     |------- FIN ----------------->|
     |                              |
     |<------ ACK ------------------|
     |                              |
     |<------ FIN ------------------|
     |                              |
     |------- ACK ----------------->|
     |                              |
  [TIME_WAIT: 2*MSL seconds]
```

---

## Deep Technical Explanation

### TCP Segment Structure

A TCP segment contains:
- **Source Port / Dest Port** (16 bits each): Identifies endpoints within a host
- **Sequence Number** (32 bits): Byte offset in the data stream
- **Acknowledgment Number** (32 bits): Next expected byte from the other side
- **Flags**: SYN, ACK, FIN, RST, PSH, URG
- **Window Size** (16 bits): Receiver's current buffer capacity (flow control)
- **Checksum**: Error detection
- **Options**: MSS negotiation, SACK, timestamps, window scaling

### Congestion Control

TCP implements congestion control through four mechanisms:

**1. Slow Start**
Connection begins with `cwnd = 1 MSS`. For every ACK received, `cwnd` doubles. This continues until `ssthresh` is reached.

**2. Congestion Avoidance**
Once `cwnd >= ssthresh`, growth is linear: `cwnd += 1 MSS per RTT`.

**3. Fast Retransmit**
On receiving 3 duplicate ACKs (indicating packet loss), retransmit without waiting for timeout.

**4. Fast Recovery**
After fast retransmit: `ssthresh = cwnd/2`, `cwnd = ssthresh + 3`. Don't go back to slow start.

```
cwnd
 ^
 |      /
 |     /  <-- congestion avoidance (linear)
 |    /
 |   / <-- slow start (exponential)
 |  /
 | /
 |/
 +-----------> time
```

### TCP State Machine

```
CLOSED
  |
  | (passive open / listen)
  v
LISTEN
  |
  | (SYN received)
  v
SYN_RCVD ----ACK rcvd----> ESTABLISHED
  ^                               |
  |                               | (FIN sent)
SYN_SENT                         v
  |                          FIN_WAIT_1
  | (SYN+ACK rcvd)               |
  v                               | (ACK rcvd)
ESTABLISHED                      v
                             FIN_WAIT_2
                                  |
                                  | (FIN rcvd)
                                  v
                             TIME_WAIT (2*MSL)
                                  |
                                  v
                               CLOSED
```

### TIME_WAIT and Why It Matters

After a connection is closed, the active closer enters `TIME_WAIT` for `2 * MSL` (Maximum Segment Lifetime, typically 60–120 seconds). This prevents:
1. Old duplicate segments from being accepted by a new connection on the same 4-tuple.
2. Lost FINs from leaving the remote side in a zombie state.

**Problem in cloud**: High-throughput services (API gateways, load balancers) can accumulate thousands of TIME_WAIT sockets, exhausting ephemeral ports.

**Solution**:
```bash
# Enable SO_REUSEADDR (application level)
# Or tune kernel:
sysctl -w net.ipv4.tcp_tw_reuse=1       # Allow reuse for outbound
sysctl -w net.ipv4.ip_local_port_range="1024 65535"
```

### IP Header and Routing

IPv4 header key fields:
- **TTL**: Decremented at each hop. Prevents routing loops. `traceroute` exploits this.
- **Protocol**: 6=TCP, 17=UDP, 1=ICMP
- **Source/Dest IP**: 32-bit addresses
- **ToS/DSCP**: Quality of service marking

IPv6 header simplifications: fixed 40-byte header, no fragmentation at routers, no checksum (delegated to transport layer).

---

## Example Code / Commands

### Inspect TCP Connections

```bash
# Show all TCP sockets with process info
ss -tulnp

# Show connection states
ss -s

# Show ESTABLISHED connections to port 443
ss -tnp state established '( dport = :443 )'

# Old style (netstat, deprecated but widely available)
netstat -tulnp
netstat -an | grep TIME_WAIT | wc -l
```

### Capture and Analyze TCP Traffic

```bash
# Capture all traffic on eth0 to port 8080
tcpdump -i eth0 port 8080 -nn -w capture.pcap

# Read capture file
tcpdump -r capture.pcap -nn

# Capture TLS client hello (port 443, show hex)
tcpdump -i eth0 'tcp port 443 and (tcp[((tcp[12:1] & 0xf0) >> 2):1] = 0x16)' -XX

# Follow TCP stream (identify SYN/SYN-ACK/ACK)
tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0' -nn
```

### TCP Kernel Parameters for Tuning

```bash
# View current settings
sysctl net.ipv4.tcp_syn_backlog
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_fin_timeout
sysctl net.ipv4.tcp_keepalive_time

# Tune for high-throughput server
sysctl -w net.ipv4.tcp_syn_backlog=4096
sysctl -w net.core.somaxconn=4096
sysctl -w net.ipv4.tcp_fin_timeout=15
sysctl -w net.ipv4.tcp_keepalive_time=60
sysctl -w net.ipv4.tcp_keepalive_intvl=10
sysctl -w net.ipv4.tcp_keepalive_probes=6

# Increase receive/send buffers for high-bandwidth connections
sysctl -w net.core.rmem_max=134217728
sysctl -w net.core.wmem_max=134217728
sysctl -w net.ipv4.tcp_rmem="4096 87380 134217728"
sysctl -w net.ipv4.tcp_wmem="4096 65536 134217728"
```

### Test TCP Connectivity

```bash
# Simple TCP connect test (no HTTP)
nc -zv target-host 443

# Test with timeout
nc -zvw3 target-host 443

# Test via specific interface
nc -s source-ip -zv target-host 443

# Trace path with TCP (not ICMP)
tcptraceroute target-host 443
```

---

## Debugging Scenario

### Problem: Service intermittently drops connections under load

**Symptoms**:
- Clients receive `connection reset` errors
- Happens only when traffic spikes above ~5000 req/s
- No errors in application logs

**Step-by-step investigation**:

```bash
# Step 1: Check SYN backlog overflow (dropped connections before accept)
watch -n1 'ss -s'
# Look for: "SYN-RECV" sockets increasing rapidly

# Also check kernel drop counter
netstat -s | grep -i "listen"
# Output: "connection requests failed" count increasing = SYN queue overflow

# Step 2: Check accept queue overflow
ss -lnt
# RECV-Q > 0 on listening socket = accept queue full

# Step 3: Increase backlog
sysctl -w net.ipv4.tcp_syn_backlog=8192
sysctl -w net.core.somaxconn=8192
# Application must also call listen() with large backlog value

# Step 4: Check for RST storms
tcpdump -i eth0 'tcp[tcpflags] & tcp-rst != 0' -nn -c 100

# Step 5: Check for TIME_WAIT exhaustion (outbound connections)
ss -s | grep TIME-WAIT
cat /proc/sys/net/ipv4/ip_local_port_range
# If TIME-WAIT count approaches port range size, you have exhaustion
```

**Root cause**: `net.core.somaxconn` was 128 (kernel default). At >5000 req/s, the accept queue overflowed and the kernel sent RST to new connections.

**Fix**: Increase backlog, enable `tcp_tw_reuse`, add connection pooling at the application layer.

---

## Interview Questions

1. **What is the difference between the SYN queue and the accept queue? What happens when each fills up?**

   *SYN queue*: Holds half-open connections (SYN received, SYN-ACK sent, waiting for ACK). Limited by `tcp_syn_backlog`. When full, new SYNs are dropped or SYN cookies are used.
   *Accept queue*: Holds fully established connections waiting for `accept()`. Limited by `somaxconn`. When full, the kernel sends RST.

2. **Explain TCP keepalive and how it differs from HTTP keepalive.**

   TCP keepalive is an OS mechanism that sends probe packets on idle TCP connections to detect dead peers. HTTP keepalive (Connection: keep-alive) is an application-layer concept that reuses an established TCP connection for multiple HTTP requests. They are independent — an HTTP connection can be kept alive at the HTTP layer but the underlying TCP may still timeout.

3. **A client says their service sees random connection timeouts to a backend. How do you diagnose?**

   Check for: packet loss (`ping`/`traceroute`), MTU issues (large packet drops), SYN queue overflow (`netstat -s`), security group rules dropping specific traffic, asymmetric routing, or TCP keepalive timeouts on long-lived idle connections.

4. **What is TCP window scaling and why does it matter for high-bandwidth connections?**

   The original TCP window field is 16 bits, capping throughput at 65535 bytes * (1/RTT). Window scaling (RFC 7323) adds a multiplier allowing windows up to 1GB. Critical for high-bandwidth, high-latency links (e.g., cross-region). Without it, a 100ms RTT link maxes out at ~5 Mbps.

5. **What is the TCP TIME_WAIT state and why does it exist?**

   After the active closer sends the final ACK, it waits for 2*MSL before fully closing. This prevents: (a) old duplicate segments from being misinterpreted by a new connection using the same 4-tuple, and (b) ensures the remote side receives the final ACK even if it's lost.

6. **How does ECMP (Equal-Cost Multi-Path) affect TCP connections, and what problems can it cause?**

   ECMP distributes traffic across multiple paths. Per-packet ECMP can reorder packets causing TCP performance degradation. Per-flow ECMP (5-tuple hashing) avoids this but can cause imbalance if flows are skewed (e.g., one large elephant flow).

7. **Explain TCP selective acknowledgment (SACK) and why it matters.**

   Without SACK, a single lost packet causes retransmission of all subsequent data (go-back-N). With SACK, the receiver informs the sender exactly which segments were received, allowing the sender to retransmit only the missing segments. Dramatically improves performance in lossy network environments.

---

## Key Takeaways

- TCP is a reliable, ordered, connection-oriented protocol — reliability is implemented through sequence numbers, ACKs, and retransmission
- The three-way handshake establishes sequence numbers; the four-way teardown ensures both sides finish sending
- TIME_WAIT is a correctness mechanism — not a bug — but it has real operational impact at scale
- Congestion control (slow start, AIMD) is TCP's mechanism for being a good network citizen
- OS-level TCP tuning (backlog sizes, buffer sizes, keepalive timers) is critical for high-throughput services
- `ss`, `tcpdump`, and `sysctl` are your primary tools for TCP-level debugging
- Understand the difference between flow control (receiver buffer) and congestion control (network capacity)
