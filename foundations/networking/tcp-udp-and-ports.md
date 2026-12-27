# TCP, UDP, and Ports (Layer 4 Transport)

Layer 4 delivers traffic to the exact **process** running on a host using **port numbers** and chooses between reliable ordered delivery (**TCP**) or low-overhead datagrams (**UDP**).

---

## 1. TCP vs. UDP

| Characteristic | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
|---|---|---|
| Connection model | Connection-oriented (3-way handshake before data) | Connectionless (fire-and-forget datagrams) |
| Reliability | Guaranteed delivery, retransmission on packet loss, strict byte ordering | Best-effort (no built-in retransmission or ordering) |
| Flow & congestion control | Yes (sliding window, slow start, congestion avoidance) | No (handled by application layer if needed, e.g., QUIC) |
| Overhead / latency | Higher (20+ byte header, handshake RTT) | Lower (8-byte header, zero handshake) |
| Common protocols | HTTP/1.1, HTTP/2, HTTPS, SSH, PostgreSQL, MySQL, Kafka | DNS queries, WireGuard VPN, NTP, HTTP/3 (QUIC), video/voice |

---

## 2. TCP 3-Way Handshake and 4-Way Teardown

Before any HTTP or TLS byte is sent over TCP, client and server establish synchronized sequence numbers:

```text
Client                         Server (LISTEN on :443)
  |  ---- 1. SYN (seq=x) --------->  |
  |  <--- 2. SYN-ACK (ack=x+1) ----  |
  |  ---- 3. ACK (ack=y+1) ------->  |
  |  ======= ESTABLISHED ==========  |
```

Closing a TCP connection gracefully uses a 4-way exchange (`FIN` -> `ACK` -> `FIN` -> `ACK`). An abrupt termination (for example, hitting a closed port or a killed process) sends **`RST` (Reset)**, which surfaces in clients as `Connection reset by peer` or `Connection refused`.

---

## 3. TCP Connection States You Must Know for Incident Triage

Inspect live sockets on Linux with `ss -tanp`. Recognizing abnormal state accumulation is a core SRE skill:

| TCP State | Meaning | Operational Signal When Count Spikes |
|---|---|---|
| `LISTEN` | Server socket waiting for incoming connections | Normal for active daemons (`nginx`, `postgres`, `sshd`) |
| `SYN_SENT` | Client sent `SYN`, waiting for `SYN-ACK` | Firewall silently dropping packets (`DROP` instead of `REJECT`) or blackhole route |
| `ESTABLISHED` | Active open connection transferring data | High count under load; check against max file descriptors (`ulimit -n`) |
| `TIME_WAIT` | Side that initiated close waits `2 * MSL` (~60s) to catch delayed packets | Normal at moderate volume; tens of thousands indicates missing HTTP keep-alive / connection pooling -> **ephemeral port exhaustion** |
| `CLOSE_WAIT` | Remote peer closed connection, waiting for **local application** to call `close()` | **Application socket leak bug** (the local app is not closing sockets properly) |

> [!IMPORTANT]
> **`Connection refused` vs. `Connection timed out`:**
> - **`Connection refused` (instant `RST`):** You reached the host, the firewall allowed the packet, and **nothing is listening** on that port (service crashed or bound only to `127.0.0.1`).
> - **`Connection timed out` (hangs in `SYN_SENT`):** Packets are being **silently dropped** by a firewall/Security Group, NACL, or broken route.

---

## 4. Port Ranges and Sockets

A **socket** is the 5-tuple `(protocol, source IP, source port, dest IP, dest port)`.

| Port Range | Category | Usage |
|---|---|---|
| `0` - `1023` | Well-known (privileged) | Require root or `CAP_NET_BIND_SERVICE` on Linux (`22`, `53`, `80`, `443`) |
| `1024` - `49151` | Registered | Databases, app servers, Kubernetes (`3306`, `5432`, `6443`, `8080`) |
| `32768` - `60999` (Linux default) | Ephemeral (dynamic) | Auto-assigned by the OS kernel as the **source port** for outbound client connections |

---

## 5. MTU, MSS, and Packet Fragmentation

- **MTU (Maximum Transmission Unit):** Maximum Layer 3 packet size a link can carry without splitting (standard Ethernet = **1500 bytes**; AWS VPC Jumbo Frames = **9001 bytes**).
- **MSS (Maximum Segment Size):** Maximum TCP payload inside one packet (`MTU - 20B IP - 20B TCP = 1460 bytes` on standard Ethernet).
- **Why it breaks VPNs and overlays (WireGuard, VXLAN, Cilium):** Tunnel headers add 40 to 80 bytes of overhead. If inner MTU is left at `1500` and ICMP "Fragmentation Needed" is blocked by a firewall (**PMTUD blackhole**), small requests (`ping`, SSH login) work while large TLS handshakes or file transfers hang indefinitely. Fix by lowering tunnel MTU (e.g., `1420` for WireGuard).

## Next Step

Continue to [DNS and cURL Debugging](dns-and-curl-debugging.md).
