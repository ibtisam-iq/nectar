# Layer 2: MAC Addresses, ARP, and VLANs

Layer 2 (the Data Link layer) moves Ethernet **frames** between devices on the **same local network segment** (subnet). While IP addresses (Layer 3) identify the final logical destination across the internet, MAC addresses (Layer 2) deliver frames hop-by-hop across each local link.

---

## 1. MAC Address vs. IP Address

| Property | MAC Address (Layer 2) | IP Address (Layer 3) |
|---|---|---|
| Format | 48-bit hex (6 bytes), e.g., `00:1a:2b:3c:4d:5e` | 32-bit IPv4 (`10.0.1.15`) or 128-bit IPv6 |
| Scope | Local network segment (broadcast domain) only | End-to-end across routed networks and the internet |
| Assignment | Burned into NIC firmware (or assigned to virtual NICs / ENIs / veth pairs) | Assigned dynamically (DHCP) or statically per subnet |
| Changes per hop? | **Yes**, rewritten by every router along the path | **No** (except when NAT rewrites it) |

A single Linux host or Kubernetes node has a separate MAC address on **every** network interface (`eth0`, `wlan0`, `docker0`, and every container `veth` interface).

---

## 2. ARP (Address Resolution Protocol)

When Host A (`10.0.1.10`) wants to send a packet to Host B (`10.0.1.20`) on the **same subnet**, it knows Host B's IP address but needs Host B's MAC address to build the Layer 2 Ethernet frame.

1. Host A checks its local **ARP cache** (`ip neigh show`).
2. If missing, Host A broadcasts an **ARP Request** (`ff:ff:ff:ff:ff:ff`) to every device on the subnet: *"Who has `10.0.1.20`? Tell `10.0.1.10`."*
3. Host B replies with a unicast **ARP Reply**: *"`10.0.1.20` is at `aa:bb:cc:dd:ee:ff`."*
4. Host A caches the mapping and transmits the Ethernet frame.

### What If the Destination Is on a *Different* Subnet?
ARP broadcasts **never cross routers**. If Host A (`10.0.1.10/24`) sends traffic to `8.8.8.8`:
- Host A sees `8.8.8.8` is outside `10.0.1.0/24`.
- Host A uses ARP to get the MAC address of its **Default Gateway (router)** (`10.0.1.1`), NOT `8.8.8.8`.
- The Ethernet frame carries **Destination MAC = Router**, while the IP packet inside still carries **Destination IP = `8.8.8.8`**.

> [!NOTE]
> **Inspecting the ARP / neighbor table on Linux:**
> ```bash
> ip neigh show
> ```
> Common states: `REACHABLE` (verified recently), `STALE` (cached, will re-verify on next traffic), `FAILED` (no ARP reply received; host down, wrong subnet mask, or L2 blocked).

---

## 3. Switches and Broadcast Domains

A Layer 2 **switch** inspects the source MAC address of incoming frames and builds a **MAC address table** mapping each MAC to a physical switch port.
- **Unicast frame (known MAC):** Forwarded only out the exact port where that MAC lives.
- **Broadcast frame (`ff:ff:ff:ff:ff:ff`, such as ARP):** Flooded out every port in the same broadcast domain.

---

## 4. VLANs (IEEE 802.1Q)

A **VLAN (Virtual LAN)** splits one physical switch into multiple isolated Layer 2 broadcast domains by inserting a 4-byte **802.1Q VLAN tag** (VLAN ID `1` to `4094`) into Ethernet frames.

- **Access port:** Belongs to a single VLAN (connects to an end server or workstation; frames are untagged).
- **Trunk port:** Carries tagged frames for multiple VLANs simultaneously (connects switches to switches, routers, or hypervisors/bare-metal Kubernetes nodes).
- Traffic between two different VLANs cannot cross at Layer 2; it must pass through a **Layer 3 router** (where firewall policies can inspect or block it).

## Next Step

Continue to [IP Addressing and Subnetting](ip-addressing-and-subnetting.md).
