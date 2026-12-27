# IP Addressing, CIDR, and Subnetting

Every cloud VPC, Kubernetes Pod CIDR, Service CIDR, and firewall rule depends on understanding IPv4 binary math, CIDR notation, and subnetting.

---

## 1. IPv4 Structure and Binary Conversion

An IPv4 address is **32 bits** long, written as four 8-bit octets (`0` to `255`) separated by dots:

```text
Decimal:  192        . 168        . 1          . 10
Binary:   11000000   . 10101000   . 00000001   . 00001010
```

Each octet uses powers of 2 from left to right:

| Bit Position | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|
| Binary for `192` | `1` | `1` | `0` | `0` | `0` | `0` | `0` | `0` |
| Binary for `168` | `1` | `0` | `1` | `0` | `1` | `0` | `0` | `0` |

Adding the bit values where `1` appears gives the decimal number (`128 + 64 = 192`; `128 + 32 + 8 = 168`).

---

## 2. Legacy IPv4 Classes (A, B, C, D, E)

Before 1993, IPv4 was divided into fixed **classful** ranges based on the first octet. Modern networks use **CIDR** instead, but legacy class names still appear in interviews and documentation:

| Class | First Octet Range | Default Mask | Purpose |
|---|---|---|---|
| **Class A** | `1.0.0.0` - `126.255.255.255` | `/8` (`255.0.0.0`) | Huge networks (~16.7 million hosts each) |
| **Class B** | `128.0.0.0` - `191.255.255.255` | `/16` (`255.255.0.0`) | Medium-large networks (65,534 hosts each) |
| **Class C** | `192.0.0.0` - `223.255.255.255` | `/24` (`255.255.255.0`) | Small networks (254 hosts each) |
| **Class D** | `224.0.0.0` - `239.255.255.255` | N/A | **Multicast** traffic (one-to-many) |
| **Class E** | `240.0.0.0` - `255.255.255.255` | N/A | Reserved for experimental/future use |

> [!NOTE]
> `127.0.0.0/8` is omitted from Class A because it is reserved for **loopback** (`127.0.0.1` = `localhost`, traffic never leaves the host). Classful addressing wasted millions of IPs (an org needing 500 IPs had to take an entire Class B of 65,534 IPs), which is why **CIDR (Classless Inter-Domain Routing)** replaced it.

---

## 3. Private vs. Public and Special-Use IPv4 Ranges

**Public IPs** are globally unique and routable on the public internet. **Private IPs** are reusable inside isolated LANs and cloud VPCs and are never routed on the public internet (they require NAT to reach the internet).

| Range (CIDR) | Standard | Purpose |
|---|---|---|
| `10.0.0.0/8` | RFC 1918 | Private network (16.7M IPs; default for enterprise VPCs and Kubernetes) |
| `172.16.0.0/12` | RFC 1918 | Private network (`172.16.0.0` - `172.31.255.255`; AWS default VPC uses `172.31.0.0/16`) |
| `192.168.0.0/16` | RFC 1918 | Private network (home routers and small office LANs) |
| `127.0.0.0/8` | RFC 1122 | Loopback (`localhost`) |
| `169.254.0.0/16` | RFC 3927 | Link-local / APIPA (also used by **AWS EC2 IMDS** at `169.254.169.254`) |
| `100.64.0.0/10` | RFC 6598 | Carrier-Grade NAT (CGNAT); also widely used by Tailscale and **AWS EKS secondary pod CIDRs** |
| `0.0.0.0/0` | Default route | Represents "all IPv4 addresses" in route tables and firewall rules |

---

## 4. CIDR Notation, Network ID, Host ID, and Broadcast ID

CIDR writes an IP address with a **prefix length** (`/N`), where `N` is the number of **network bits** (the subnet mask) and `32 - N` is the number of **host bits**:

```text
10.0.1.0/24
  ├── Network bits (N = 24): 10.0.1   (Subnet mask: 255.255.255.0)
  └── Host bits (h = 32 - 24 = 8): .0 to .255
```

### Core Formulas
- **Total IPs in subnet:** $2^{(32 - N)}$
- **Standard usable host IPs:** $2^{(32 - N)} - 2$ (subtracting the **Network ID** [first IP, all host bits `0`] and **Broadcast Address** [last IP, all host bits `1`])
- **AWS VPC usable host IPs:** $2^{(32 - N)} - 5$ (see AWS Reserved IPs below)

### CIDR Cheat Sheet (Memorize These)

| Prefix | Subnet Mask | Total IPs | Standard Usable | AWS Usable | Common Use |
|---|---|---:|---:|---:|---|
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 | N/A (AWS max VPC is `/16`) | Entire `10.0.0.0/8` space |
| `/16` | `255.255.0.0` | 65,536 | 65,534 | 65,531 | Maximum AWS VPC CIDR |
| `/20` | `255.255.240.0` | 4,096 | 4,094 | 4,091 | Large EKS worker subnet |
| `/24` | `255.255.255.0` | 256 | 254 | 251 | Standard subnet per AZ |
| `/25` | `255.255.255.128` | 128 | 126 | 123 | Half of a `/24` |
| `/26` | `255.255.255.192` | 64 | 62 | 59 | Quarter of a `/24` |
| `/27` | `255.255.255.224` | 32 | 30 | 27 | Small ALB / NAT subnet |
| `/28` | `255.255.255.240` | 16 | 14 | 11 | Minimum AWS subnet size |
| `/32` | `255.255.255.255` | 1 | 1 | 1 | Single exact host IP (firewall/route rule) |

---

## 5. Step-by-Step Subnetting Example (Splitting a `/24`)

Every time you **add 1 bit** to the prefix (`/24` -> `/25`), you **double the number of subnets** and **cut the size of each subnet in half**.

### Splitting `10.0.1.0/24` into 4 Equal Subnets (`/26`)
1. We need 4 subnets ($2^2 = 4$), so borrow **2 bits** from the host portion: `/24 + 2 = /26`.
2. Block size (step) = $2^{(32 - 26)} = 2^6 = 64$ IPs per subnet.
3. List the 4 subnets by stepping by `64`:

| Subnet | CIDR | Network ID | First Usable | Last Usable | Broadcast ID |
|---|---|---|---|---|---|
| 1 | `10.0.1.0/26` | `10.0.1.0` | `10.0.1.1` | `10.0.1.62` | `10.0.1.63` |
| 2 | `10.0.1.64/26` | `10.0.1.64` | `10.0.1.65` | `10.0.1.126` | `10.0.1.127` |
| 3 | `10.0.1.128/26` | `10.0.1.128` | `10.0.1.129` | `10.0.1.190` | `10.0.1.191` |
| 4 | `10.0.1.192/26` | `10.0.1.192` | `10.0.1.193` | `10.0.1.254` | `10.0.1.255` |

---

## 6. AWS VPC: The 5 Reserved IP Addresses per Subnet

In every AWS VPC subnet (for example, `10.0.1.0/24`), AWS reserves **5 IPs** (the first 4 and the last 1), leaving `256 - 5 = 251` usable IPs:

| Offset | Example in `10.0.1.0/24` | AWS Reservation Purpose |
|---|---|---|
| `.0` | `10.0.1.0` | Network address |
| `.1` | `10.0.1.1` | Reserved by AWS for the **VPC router** |
| `.2` | `10.0.1.2` | Reserved by AWS for the **VPC DNS server** (base VPC CIDR + 2) |
| `.3` | `10.0.1.3` | Reserved by AWS for future use |
| `.255` | `10.0.1.255` | Network broadcast address (AWS VPC does not support broadcast, but still reserves it) |

> [!WARNING]
> **AWS EKS IP Exhaustion Trap:** With the AWS VPC CNI, every Kubernetes pod gets a real VPC subnet IP. Placing EKS worker nodes in tiny `/26` subnets (only 59 usable AWS IPs) causes pods to stick in `Pending` with `failed to assign an IP address` even when CPU and RAM are plentiful. Size EKS subnets at `/22` or `/20`, enable **Prefix Delegation**, or attach a `100.64.0.0/16` secondary CIDR.

---

## 7. IPv6 Essentials

IPv6 uses **128 bits** written as eight 16-bit hexadecimal groups (e.g., `2001:0db8:85a3::8a2e:0370:7334`).
- `::` compresses one contiguous run of all-zero groups.
- `::1/128` is IPv6 loopback (equivalent to `127.0.0.1`).
- `::/0` is the IPv6 default route (equivalent to `0.0.0.0/0`).
- Standard IPv6 subnet size is `/64`, eliminating IPv4 subnet exhaustion and NAT complexity.

## Next Step

Continue to [Routing, NAT, and Firewalls](routing-nat-and-firewalls.md).
