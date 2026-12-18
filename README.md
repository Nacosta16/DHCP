# DHCP Server and DHCP Relay Lab

## Overview

This lab demonstrates centralized DHCP management across multiple networks using Cisco IOS routers.

A Cisco 2911 router is configured as the DHCP server, providing dynamic IP address allocation to both a directly connected LAN and a remote LAN. A second router acts as a DHCP relay agent using the `ip helper-address` command to forward DHCP requests between networks.

## Objectives

- Configure DHCP pools for multiple networks.
- Assign IP addresses dynamically to client devices.
- Configure DHCP excluded addresses.
- Implement DHCP relay using `ip helper-address`.
- Configure static routing between networks.
- Verify DHCP assignments and end-to-end connectivity.

## [Video Demonstration]() 

## Network Topology

**Devices Used**
- 2x Cisco 2911 Routers
- 2x Cisco 2960 Switches
- 4x End Devices (PCs)

**Networks**

| Network | Subnet | Gateway |
|---|---|---|
| LAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| WAN Link | 10.0.0.0/30 | N/A |

## Key Commands Used

**DHCP Configuration**
- `ip dhcp pool`
- `network`
- `default-router`
- `dns-server`
- `ip dhcp excluded-address`

**DHCP Relay**
- `ip helper-address`

**Routing**
- `ip route`

**Verification**
- `show ip dhcp binding`
- `show ip dhcp pool`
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
