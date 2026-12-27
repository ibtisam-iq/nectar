# Routing, NAT, and Firewalls

Once hosts have IP addresses and subnets, **routing** decides where packets go next, **NAT** translates private IPs to public IPs, and **firewalls** decide which traffic is allowed or dropped.

---

## 1. Routing Tables and Longest Prefix Match

Every host and router maintains a **routing table** mapping destination CIDR blocks to a next hop (interface or gateway IP):

| Destination CIDR | Target / Next Hop | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Traffic stays inside the VPC |
| `10.20.0.0/16` | `pcx-01234567` | Traffic goes across VPC peering |
| `0.0.0.0/0` | `igw-0abcdef1` (or `nat-09876543`) | **Default route** for everything else (the internet) |

**Longest Prefix Match rule:** When a destination IP matches multiple routes, the router always chooses the **most specific** route (the largest `/N` prefix). For example, `10.20.1.5` matches both `0.0.0.0/0` (`/0`) and `10.20.0.0/16` (`/16`), so `/16` wins.

---

## 2. Inbound vs. Outbound Connections

Direction is always defined by **who initiates the TCP connection**, not which direction data flows afterward:

- **Outbound (Egress):** Your machine initiates the connection (`SYN`) to a remote server (for example, running `curl https://github.com` or `apt update`).
- **Inbound (Ingress):** A remote client initiates the connection (`SYN`) toward a port listening on your machine (for example, a user hitting port `443` on your Nginx server).

> [!IMPORTANT]
> Once an outbound connection is established, **response traffic flows back over that same connection** even when inbound ports are completely closed. This is how Cloudflare Tunnels and reverse SSH tunnels expose services from private machines behind NAT with zero open inbound ports.

---

## 3. NAT (Network Address Translation)

Private RFC 1918 IPs (`10.x.x.x`, `192.168.x.x`) cannot route on the public internet. NAT rewrites IP headers at the network boundary:

| NAT Type | What It Rewrites | Real-World Example |
|---|---|---|
| **SNAT (Source NAT)** | Rewrites the **source** private IP to a public IP on outbound traffic | AWS **NAT Gateway** allowing private EKS nodes to pull container images from the internet |
| **PAT / Masquerade** | Many private hosts share **one** public IP by tracking unique source port numbers in a NAT translation table | Home Wi-Fi router; `iptables -t nat -A POSTROUTING -j MASQUERADE` |
| **DNAT (Destination NAT)** | Rewrites the **destination** IP/port on inbound traffic to forward it to an internal host | Port forwarding; Kubernetes `kube-proxy` translating a `ClusterIP` to a Pod IP |

### Public Subnet vs. Private Subnet (AWS VPC Model)
- **Public Subnet:** Route table has `0.0.0.0/0 -> Internet Gateway (IGW)` and instances have public IPs. Used for ALBs, NAT Gateways, and Bastions.
- **Private Subnet:** Route table has `0.0.0.0/0 -> NAT Gateway` (outbound internet only; unreachable directly from the internet). Used for EKS worker nodes, backend APIs, and RDS databases.

---

## 4. Stateful vs. Stateless Firewalls

| Feature | Stateful Firewall | Stateless Firewall |
|---|---|---|
| **Examples** | **AWS Security Groups**, `nftables`/`iptables` with `conntrack` (`ESTABLISHED,RELATED`) | **AWS Network ACLs (NACLs)** |
| **Return traffic** | **Automatically allowed** if the initiating request was allowed | Must be **explicitly allowed** in both directions (including ephemeral return ports `1024-65535`) |
| **Rule types** | Allow rules only (implicit deny at end) | Both Allow and explicit Deny rules (evaluated in numbered order) |
| **Scope in AWS** | Attached to ENIs / EC2 instances / ALBs / RDS | Attached to entire Subnets |

> [!WARNING]
> A classic cloud outage occurs when an engineer restricts an AWS NACL outbound rule to port `443` only, forgetting that inbound HTTPS responses return to the client's **ephemeral port** (`1024-65535`). Because NACLs are stateless, blocking outbound ephemeral ports silently breaks inbound HTTPS.

## Next Step

Continue to [TCP, UDP, and Ports](tcp-udp-and-ports.md).
