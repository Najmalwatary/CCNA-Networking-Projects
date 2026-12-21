# DAY 29 — Enterprise WAN & Network Security

## Project Overview

This project demonstrates a multi-site enterprise network connecting a Headquarters (HQ) with two remote branches through WAN connections.

The network provides centralized DHCP services, dynamic routing, Internet connectivity, and access control policies to improve network security.

The main objective is to simulate a realistic enterprise WAN infrastructure while ensuring reliable communication between different locations and controlled access to internal resources.

## Network Topology

![Enterprise WAN Topology](screenshots/01-Network-Topology.png)

## Network Devices

| Device | Role |
|---|---|
| HQ-R1 | Headquarters Router |
| BR1-R1 | Branch 1 Router |
| BR2-R1 | Branch 2 Router |
| ISP-R1 | ISP Router |
| HQ-SW1 | Headquarters Switch |
| BR1-SW1 | Branch 1 Switch |
| BR2-SW1 | Branch 2 Switch |
| HQ-SERVER | Central DHCP and DNS Server |
| INTERNET-SERVER | External Web Server |
| 6 PCs | End-user devices |

## IP Addressing Plan

| Network Segment | Network Address |
|---|---|
| HQ LAN | 192.168.10.0/24 |
| Branch 1 LAN | 192.168.20.0/24 |
| Branch 2 LAN | 192.168.30.0/24 |
| HQ – Branch 1 WAN | 10.0.0.0/30 |
| HQ – Branch 2 WAN | 10.0.0.4/30 |
| HQ – ISP Link | 209.165.201.0/24 |
| ISP Server Network | 198.51.100.0/24 |

### Key IP Addresses

| Device | Interface | IP Address |
|---|---|---|
| HQ-R1 | G0/0 | 192.168.10.1 |
| HQ-R1 | G0/1 | 209.165.201.2 |
| HQ-R1 | S0/0/0 | 10.0.0.1 |
| HQ-R1 | S0/0/1 | 10.0.0.5 |
| BR1-R1 | G0/0 | 192.168.20.1 |
| BR1-R1 | S0/0/0 | 10.0.0.2 |
| BR2-R1 | G0/0 | 192.168.30.1 |
| BR2-R1 | WAN Interface | 10.0.0.6 |
| ISP-R1 | G0/0 | 209.165.201.1 |
| ISP-R1 | G0/1 | 198.51.100.1 |
| HQ-SERVER | NIC | 192.168.10.10 |
| INTERNET-SERVER | NIC | 198.51.100.10 |

## Technologies Implemented

### 1. WAN Connectivity and Dynamic Routing
- Connected Headquarters to two remote branches using serial WAN links.
- Configured RIPv2 dynamic routing.
- Configured a default static route toward the ISP.
- Advertised the default route to internal routers.

### 2. Centralized DHCP Services
- Configured a centralized DHCP server at Headquarters.
- Created separate DHCP pools for HQ, Branch 1, and Branch 2.
- Configured DHCP Relay using `ip helper-address` on branch routers.
- Verified automatic IP address assignment across all three LANs.

### 3. Network Address Translation (NAT/PAT)
- Configured NAT Overload (PAT) on HQ-R1.
- Used the HQ router's outside interface address for internal client translations.
- Enabled Internet access for all three internal networks.

### 4. Network Security Using Extended ACLs
- Configured an extended ACL named `BRANCH2-SECURITY`.
- Allowed DHCP traffic to the central server.
- Denied traffic from Branch 2 (`192.168.30.0/24`) to the HQ server (`192.168.10.10`).
- Allowed other permitted network traffic.

### 5. Internet Connectivity
- Configured an ISP router to simulate an external network.
- Connected an external server to the ISP network.
- Verified connectivity from Headquarters and both remote branches.

## Configuration and Verification

### IP Addressing and DHCP

Verified that devices in all three locations received IP addresses automatically from the centralized DHCP server.

![IP Addressing and DHCP Verification](screenshots/02-IP-Addressing-DHCP.png)

### WAN Routing and Connectivity

Verified successful communication between Headquarters and both remote branches using ICMP tests.

![WAN Routing Connectivity](screenshots/03-WAN-Routing-Connectivity.png)

### ACL Security Policy

Verified the extended ACL configuration and its match counters.

The security policy successfully blocks Branch 2 from accessing the central HQ server while allowing DHCP traffic and other permitted traffic.

![ACL Security Policy](screenshots/04-ACL-Security-Policy.png)

### PAT Translation Verification

Verified that internal private IP addresses are translated to the HQ router's outside IP address.

![PAT Translations](screenshots/05-PAT-Translations.png)

### Internet Connectivity Testing

Successfully tested connectivity to the external server (`198.51.100.10`) from Headquarters, Branch 1, and Branch 2.

![Internet Connectivity](screenshots/06-Internet-Connectivity.png)

## Final Verification Results

| Test | Result |
|---|---|
| HQ to Branch 1 Connectivity | Successful |
| HQ to Branch 2 Connectivity | Successful |
| Branch-to-Branch Connectivity | Successful |
| Centralized DHCP | Successful |
| DHCP Relay | Successful |
| RIPv2 Dynamic Routing | Successful |
| PAT Translation | Successful |
| Internet Connectivity | Successful |
| Branch 2 Access Restriction | Successfully Enforced |

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- RIPv2
- DHCP and DHCP Relay
- NAT Overload (PAT)
- Extended Access Control Lists (ACLs)
- Serial WAN Connectivity
- ICMP Testing

## Project Information

**Challenge:** 30 Projects in 30 Days  
**Day:** 29/30  
**Project:** Enterprise WAN & Network Security  
**Platform:** Cisco Packet Tracer

---

*This project is part of a practical networking portfolio focused on enterprise network design, WAN connectivity, centralized services, and network security.*