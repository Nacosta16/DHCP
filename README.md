# DHCP Server and DHCP Relay Lab
 
## Overview
 
This lab demonstrates centralized DHCP management across multiple networks using Cisco IOS routers and a dedicated DHCP server.
 
A server in the IT Department is configured as the DHCP server, providing dynamic IP address allocation to both its directly connected LAN and a remote LAN. A second router acts as a DHCP relay agent using the `ip helper-address` command to forward DHCP requests between networks.
 
## Objectives
 
- Configure DHCP pools for multiple networks on a dedicated server.
- Assign IP addresses dynamically to client devices.
- Reserve static addresses by setting each pool's starting IP address.
- Implement DHCP relay using `ip helper-address`.
- Configure static routing between networks.
- Verify DHCP assignments and end-to-end connectivity.
 
## [Video Demonstration]() 
 
## Network Topology
 <img width="1460" height="700" alt="topology" src="https://github.com/user-attachments/assets/b66c1e5a-b575-48ca-a16b-6e0442e6fdf8" />

**Devices Used**
- 2x Cisco 2911 Routers
- 2x Cisco 2960 Switches
- 1x Server (DHCP Server)
- 4x End Devices (PCs)
 
**Networks**
 
| Network | Subnet | Gateway |
|---|---|---|
| LAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| WAN Link | 10.0.0.0/30 | N/A |
 
**DHCP Server**
 
| Setting | Value |
|---|---|
| IP Address | 192.168.10.2/24 (static) |
| Default Gateway | 192.168.10.1 |
 
## Key Commands Used
 
**DHCP Server (Services → DHCP)**
- Pool for LAN 10: default gateway, DNS server, starting IP address, subnet mask
- Pool for LAN 20: default gateway, DNS server, starting IP address, subnet mask
 
**DHCP Relay**
- `ip helper-address`
 
**Routing**
- `ip route`
 
**Verification**
- `ipconfig /all`
- `ipconfig /renew`
- `show ip interface`
- `show ip route`
 
## Lab Results
 
- Successfully configured DHCP services for two separate networks.
- Verified dynamic IP address allocation on local and remote LANs.
- Successfully implemented DHCP relay between routers.
- Verified inter-network connectivity using ICMP.
 
## Key Takeaways
 
This lab demonstrates how DHCP can be centrally managed across multiple networks without requiring a separate DHCP server on every subnet.
 
It also highlights the role of DHCP relay agents in forwarding client broadcast requests to a remote DHCP server.
 
## Tools
 
- Cisco Packet Tracer
 
