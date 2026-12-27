# Accessing Services on Private Machines

Production databases, internal dashboards, and Kubernetes control planes intentionally live in **private subnets** with no public IP. Understanding bind addresses (`127.0.0.1` vs. `0.0.0.0`) and secure access patterns lets you reach them without exposing them to the internet.

> [!NOTE]
> For Linux `ssh -L`, `-R`, `-D`, and `ProxyJump` syntax details, see [Linux Module 14: SSH Tunnels](../linux/14-ssh-and-remote-access/ssh-tunnels.md).

---

## 1. Bind Addresses: `127.0.0.1` vs. `0.0.0.0`

When a service starts, its **bind address** controls which network interfaces can reach it:

- **`127.0.0.1:8080` (Loopback only):** Reachable **only** from processes on the exact same machine (or inside the same container/Pod network namespace). Remote hosts receive `Connection refused`, even if the firewall is open.
- **`0.0.0.0:8080` (All IPv4 interfaces):** Listens on loopback **and** every private/public NIC on the host. Required inside Docker containers and Kubernetes pods so external traffic or kube-proxy can reach the container.

---

## 2. Five Standard Ways to Reach Private Infrastructure

| Method | How It Works | Inbound Ports Needed? | Best Use Case |
|---|---|---|---|
| **SSH Bastion (`ProxyJump`)** | Connect through a hardened public jump host (`ssh -J bastion private-host`) | TCP `22` on bastion only | Traditional VPC SSH access |
| **SSH Local Port Forwarding (`-L`)** | Maps a local port on your laptop through SSH to a private DB/UI (`ssh -L 5432:rds-host:5432 bastion`) | TCP `22` on bastion only | Temporary access to private RDS, Kibana, or Grafana |
| **AWS SSM Session Manager** | AWS Systems Manager agent on the private EC2 opens an **outbound** channel to AWS APIs; IAM controls access | **Zero** (no bastion, no port 22) | Modern AWS production standard (full CloudTrail audit logs) |
| **Cloudflare Tunnel (`cloudflared`)** | Outbound encrypted tunnel from private host to Cloudflare Edge with optional Zero-Trust auth | **Zero** | Exposing private web UIs on HTTPS domains behind CGNAT/NAT |
| **WireGuard / Tailscale VPN** | Encrypted Layer 3 mesh/overlay network giving your laptop a private routable IP inside the network | UDP `51820` on VPN server (or zero with Tailscale NAT traversal) | Persistent private network access for engineering teams |

> [!CAUTION]
> Never expose databases (`5432`, `3306`, `6379`), Kubernetes API servers (`6443`), or internal admin UIs directly to `0.0.0.0/0` on a public IP. Use SSM Session Manager, SSH port forwarding, or a VPN.

## Next Step

Continue to [End-to-End Packet Journey](packet-journey.md).
