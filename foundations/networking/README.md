# Networking Foundations for DevOps, Cloud, SRE, and Security

Networking is the substrate beneath every cloud VPC, Kubernetes cluster, load balancer, firewall, and TLS handshake. This section builds the complete protocol-level mental model from Layer 2 frames up to Layer 7 HTTP/TLS and full browser-to-server packet journeys.

> [!NOTE]
> This section covers **networking theory, math, protocols, and cloud/DevOps architecture**. For host-level Linux commands (`ip`, `ss`, `nmcli`, `tcpdump`, `nftables`), see [Linux Module 13: Networking](../linux/13-networking/README.md). For reverse-proxy configuration, see [Nginx](../nginx/configuration-and-reverse-proxy.md).

---

## 1. Curriculum Map (Read Bottom-Up: Layer 2 to Layer 7)

| Order | Guide | Core Topics |
|---|---|---|
| 1 | [OSI and TCP/IP Models](osi-model.md) | 7 OSI layers vs. 4 TCP/IP layers, encapsulation/decapsulation, protocols and devices by layer |
| 2 | [Layer 2: MAC, ARP, and VLANs](mac-and-arp.md) | MAC addresses, ARP resolution, switches, broadcast domains, and 802.1Q VLAN tagging |
| 3 | [IP Addressing and Subnetting](ip-addressing-and-subnetting.md) | Binary math, legacy Classes A-E, RFC 1918 private ranges, CIDR (`/8`, `/16`, `/24`, `/28`, `/32`), Network/Broadcast/Host calculations, splitting subnets, AWS 5 reserved IPs, and IPv6 |
| 4 | [Routing, NAT, and Firewalls](routing-nat-and-firewalls.md) | Default gateways, routing tables, longest prefix match, inbound vs. outbound traffic, SNAT/DNAT/PAT, stateful Security Groups vs. stateless NACLs |
| 5 | [TCP, UDP, and Ports](tcp-udp-and-ports.md) | TCP vs. UDP, 3-way handshake, 4-way teardown, TCP states (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`, `CLOSE_WAIT`), ephemeral ports, and MTU/MSS |
| 6 | [DNS and cURL Debugging](dns-and-curl-debugging.md) | Recursive vs. authoritative DNS, Root/TLD/NS hierarchy, record types, TTL, `dig`, and `curl --resolve` vs. `-H "Host:"` with SNI |
| 7 | [HTTP and Load Balancing](http-and-load-balancing.md) | HTTP/1.1 vs. HTTP/2 vs. HTTP/3, L4 vs. L7 load balancers, forward vs. reverse proxies, CORS, and WebSockets |
| 8 | [SSL/TLS Certificates Guide](ssl-tls-certificates-guide.md) | Asymmetric/symmetric crypto, TLS 1.3 handshake, X.509 chains, CAs, `fullchain.pem` vs. `privkey.pem`, SNI, mTLS, and ACME/Let's Encrypt |
| 9 | [Custom Domain HTTPS Setup](ssl-custom-domain-setup.md) | Comparing public HTTPS (EC2 + Nginx + Certbot/ACM) vs. private/NAT'd HTTPS (Cloudflare Tunnel) |
| 10 | [Accessing Private Machines](accessing-private-machines.md) | `127.0.0.1` vs. `0.0.0.0`, Bastion hosts, SSH tunnels, Cloudflare Tunnels, AWS SSM, and WireGuard |
| 11 | [End-to-End Packet Journey](packet-journey.md) | Full trace from typing a URL in a browser to receiving the rendered HTTP response |

---

## 2. Quick Reference: Essential Ports

| Port | Protocol | Service |
|---|---|---|
| `22` | TCP | SSH / SFTP |
| `53` | UDP / TCP | DNS (UDP for standard queries; TCP for zone transfers and large responses) |
| `80` | TCP | HTTP |
| `123` | UDP | NTP (time sync; critical for TLS and distributed consensus) |
| `443` | TCP / UDP | HTTPS (TCP for HTTP/1.1 & HTTP/2; UDP for HTTP/3 QUIC) |
| `2379-2380` | TCP | Kubernetes `etcd` client and peer communication |
| `3306` | TCP | MySQL / MariaDB |
| `5432` | TCP | PostgreSQL |
| `6379` | TCP | Redis / Valkey |
| `6443` | TCP | Kubernetes API Server |
| `10250` | TCP | Kubernetes Kubelet API |
| `51820` | UDP | WireGuard VPN |
