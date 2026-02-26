<div align="center">

# GRE Tunnels Between Three Bank Branches

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-GRE-2ea44f)

</div>

---

## Overview

Three bank branches with a GRE tunnel on every side of the triangle: Tunnel0, Tunnel1 and Tunnel2. OSPF area 0 routes nine VLANs.

| Item | Detail |
|---|---|
| **Lab date** | 27 February 2026 |
| **Tunnels** | R1 to R3 Tunnel0, R1 to R2 Tunnel1, R2 to R3 Tunnel2 |
| **Tunnel networks** | 20.1.1.0/30 and 30.1.1.0/30 seen on R-3 |
| **Routing** | OSPF process 1, area 0 |
| **VLANs** | 6 for PCs and 3 for Wi-Fi |
| **Routers** | Three 2911 routers |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
interface Tunnel1
 ip address 20.1.1.2 255.255.255.252
 mtu 1476
 tunnel source Serial0/0/1
 tunnel destination 2.1.1.1
!
interface Tunnel2
 ip address 30.1.1.1 255.255.255.252
 mtu 1476
 tunnel source Serial0/0/1
 tunnel destination 3.1.1.2
```

## Verification

### Tunnel configuration

Both tunnels in the running configuration.

![Tunnel configuration](01-tunnel-configuration.png)

### Tunnel1 status

Tunnel1 is up.

![Tunnel1 status](02-tunnel1-status.png)

### Tunnel2 status

Tunnel2 is up. The transport MTU is 1476 bytes.

![Tunnel2 status](03-tunnel2-status.png)

### Interface brief

Both tunnels are up/up on R-3.

![Interface brief](04-interface-brief.png)

### OSPF routes

OSPF routes, still leaving through the serial interfaces.

![OSPF routes](05-ospf-routes.png)

### R3 route table

The complete table on R-3.

![R3 route table](06-r3-route-table.png)

### Telnet R3 routes

The same table over Telnet.

![Telnet R3 routes](07-telnet-r3-routes.png)

### Ping between branches

Ping between branches: 0% loss.

![Ping between branches](08-ping-between-branches.png)

### SSH user1

SSH to R-2.

![SSH user1](09-ssh-user1.png)

### SSH user2

The second SSH user.

![SSH user2](10-ssh-user2.png)

> 📝 **Note:** Tunnel2 uses Serial0/0/1 as its source although the link to 3.1.1.2 is on Serial0/0/0. The output shows the tunnel up, but the matching source would be Serial0/0/0.

## Key Takeaways

- GRE adds 24 bytes, so the usable size is 1500 - 24 = 1476.
- The number of tunnels in a full mesh grows quickly: 3 sites need 3 tunnels, 10 sites need 45. That is why DMVPN exists.
- Match the tunnel source with the interface that really faces the peer.

## Files

| File | Description |
|---|---|
| `GRE-Tunnels-Full-Mesh-Between-Three-Bank-Branches.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-tunnel-configuration.png` to `10-ssh-user2.png` | Verification screenshots |

*Lab completed on 27 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
