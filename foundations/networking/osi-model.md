# OSI and TCP/IP Models

The **OSI (Open Systems Interconnection)** model divides network communication into 7 conceptual layers so engineers can isolate faults systematically instead of guessing. Real-world internet protocols follow the more compact 4-layer **TCP/IP** model, but troubleshooting conversations in DevOps, SRE, and Cloud almost always use OSI layer numbers (L2, L3, L4, L7).

---

## 1. OSI 7 Layers vs. TCP/IP 4 Layers

| OSI Layer | Name | Data Unit (PDU) | Key Protocols / Concepts | Devices / Cloud Equivalents | TCP/IP Layer |
|---|---|---|---|---|---|
| **L7** | Application | Data | HTTP/HTTPS, DNS, SSH, SMTP, gRPC | Reverse Proxy (Nginx, Envoy), AWS ALB, WAF, Gateway API | Application |
| **L6** | Presentation | Data | TLS/SSL encryption, JSON/Protobuf encoding, gzip | TLS terminator | Application |
| **L5** | Session | Data | Session state, keep-alive, connection persistence | Load balancer stickiness | Application |
| **L4** | Transport | Segment (TCP) / Datagram (UDP) | TCP, UDP, Ports (`80`, `443`, `5432`) | AWS NLB, kube-proxy, stateful firewalls | Transport |
| **L3** | Network | Packet | IPv4, IPv6, ICMP (`ping`), BGP, OSPF, Routing | Routers, AWS Route Tables, VPC, Transit Gateway | Internet |
| **L2** | Data Link | Frame | Ethernet, MAC addresses, ARP, VLAN (802.1Q) | Switches, Linux bridges, VPC ENI | Network Access |
| **L1** | Physical | Bits | Fiber, copper Ethernet, Wi-Fi radio, NICs | Cables, transceivers, physical NICs | Network Access |

---

## 2. Encapsulation and Decapsulation

When an application sends data, each layer going **down** the stack (L7 -> L1) wraps the payload with its own header (**encapsulation**). On the receiving machine, each layer going **up** the stack (L1 -> L7) reads and strips its header (**decapsulation**).

```text
Sender (Encapsulation: L7 -> L1)              Receiver (Decapsulation: L1 -> L7)
--------------------------------              ----------------------------------
[ HTTP Payload ]                       L7     [ HTTP Payload ]
[ TCP Header | HTTP ]                  L4     [ TCP Header | HTTP ]
[ IP Header | TCP | HTTP ]             L3     [ IP Header | TCP | HTTP ]
[ Eth Header | IP | TCP | HTTP | FCS ] L2     [ Eth Header | IP | TCP | HTTP | FCS ]
        |                                                     ^
        +--------------- Physical wire / Fiber (L1) ----------+
```

- **L2 header (MAC addresses)** changes at **every router hop** along the path.
- **L3 header (Source/Destination IP)** stays end-to-end (except when rewritten by NAT).
- **L4 header (Source/Destination Port)** identifies which process on each host owns the traffic.

---

## 3. Using OSI for Production Troubleshooting

When a service is unreachable, debug **bottom-up** (or isolate the exact failing layer):

| Layer | Question to Ask | Quick Check |
|---|---|---|
| **L2** | Is the interface up and resolving local neighbor MACs? | `ip link show`, `ip neigh show` |
| **L3** | Does the host have an IP and a valid route to the destination? | `ip addr`, `ip route get <ip>`, `ping` |
| **L4** | Is the target port listening and reachable through firewalls? | `ss -tlnp`, `nc -zv <host> <port>` |
| **L7 (DNS/TLS/HTTP)** | Does DNS resolve, does TLS verify, and what HTTP status comes back? | `dig <host>`, `curl -v https://<host>` |

> [!TIP]
> In cloud and Kubernetes debugging, distinguish **L4 load balancers** (AWS NLB, routes purely by IP and port without inspecting HTTP) from **L7 load balancers** (AWS ALB, Nginx, Envoy Gateway API, which terminate TLS and route by HTTP hostname, path, and headers).

## Next Step

Continue to [Layer 2: MAC, ARP, and VLANs](mac-and-arp.md).
