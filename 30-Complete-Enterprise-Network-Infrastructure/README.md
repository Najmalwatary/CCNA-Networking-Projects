# 30 — Complete Enterprise Network Infrastructure

## Project Overview

A complete enterprise network infrastructure designed and implemented using **Cisco Packet Tracer** as part of the **30 Projects in 30 Days** networking challenge.

The project simulates a multi-site enterprise network consisting of a central headquarters (HQ), two branch offices, an ISP connection, and centralized network services.

The network is designed with a focus on scalability, redundancy, network segmentation, dynamic routing, centralized services, and secure access.

## Project Objectives

- Design a scalable enterprise network architecture.
- Implement VLAN-based network segmentation.
- Configure Layer 3 switching and inter-VLAN routing.
- Implement network redundancy using HSRP.
- Configure link aggregation using LACP EtherChannel.
- Establish dynamic routing using OSPF.
- Deploy centralized DHCP and DNS services.
- Provide connectivity between headquarters and branch offices.
- Implement NAT Overload (PAT) for external connectivity.
- Apply Layer 2 security using Port Security.
- Verify end-to-end network connectivity and redundancy.

## Network Topology

The infrastructure consists of **27 network devices** distributed across the following components:

| Component | Devices |
|---|---|
| Routers | 4 |
| Multilayer and Access Switches | 8 |
| Servers | 3 |
| End Devices | 12 |
| **Total** | **27** |

### Network Architecture

- **Headquarters (HQ):** A hierarchical network architecture consisting of Core, Distribution, and Access layers.
- **Branch 1:** A separate branch network connected to HQ through a WAN serial link.
- **Branch 2:** Another branch network connected to HQ through a WAN serial link.
- **ISP:** Simulated external network connectivity.
- **Centralized Services:** DHCP, DNS, HTTP, and TFTP servers hosted at headquarters.

## Network Segmentation

The headquarters network is divided into multiple VLANs to separate departments and improve network management.

| VLAN ID | VLAN Name | Network Address | Default Gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | FINANCE | 192.168.40.0/24 | 192.168.40.1 |
| 50 | MARKETING | 192.168.50.0/24 | 192.168.50.1 |
| 60 | CUSTOMER-SERVICE | 192.168.60.0/24 | 192.168.60.1 |
| 70 | SERVERS | 192.168.70.0/24 | 192.168.70.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

### Branch Networks

| Location | Network Address | Default Gateway |
|---|---|---|
| Branch 1 | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 | 192.168.120.0/24 | 192.168.120.1 |

## Technologies Implemented

### 1. Switching and Network Segmentation

- VLAN creation and configuration.
- Access and trunk port configuration.
- Inter-VLAN routing using Layer 3 switches.
- Rapid PVST+ for Layer 2 loop prevention.
- LACP EtherChannel for link aggregation.

### 2. Network Redundancy

**Hot Standby Router Protocol (HSRP)** was configured across the Distribution Layer to provide redundant default gateways.

- DIST-SW1 acts as the Active gateway for VLANs 10, 30, 50, and 70.
- DIST-SW2 acts as the Active gateway for VLANs 20, 40, 60, and 99.
- Each switch provides Standby gateway functionality for the remaining VLANs.
- Priority configuration and preemption are enabled.

**HSRP Failover Testing:**

A controlled failure test was performed by shutting down selected SVIs on DIST-SW1.

The results confirmed that DIST-SW2 successfully transitioned from Standby to Active for the affected VLANs. After restoring the interfaces, the original Active/Standby distribution was automatically recovered.

### 3. Dynamic Routing

**Open Shortest Path First (OSPFv2)** was implemented using:

- Process ID: 10
- Area: 0
- Dynamic route exchange between HQ, Core, Distribution, and branch routers.
- Default route propagation from HQ toward the internal network.

OSPF neighbor relationships were verified successfully.

### 4. Centralized Network Services

The following services were deployed:

| Service | Server IP Address |
|---|---|
| DHCP / DNS | 192.168.70.10 |
| Web Server | 192.168.70.20 |
| TFTP Server | 192.168.70.30 |

**DHCP:**
- Centralized DHCP address allocation.
- Separate DHCP pools for headquarters VLANs and branch networks.
- DHCP Relay using `ip helper-address`.

**DNS:**
- Configured the DNS record `www.enterprise.local`.
- Successfully resolved the internal domain name to the Web Server.

**HTTP:**
- Hosted a web service accessible through the internal DNS name.
- Verified access from headquarters and branch networks.

**TFTP:**
- Configured a centralized TFTP server for network backup and file transfer operations.

### 5. WAN and External Connectivity

- Serial WAN connections between headquarters and both branches.
- OSPF-based routing between the sites.
- ISP connectivity through a dedicated router.
- NAT Overload (PAT) configured on the HQ router.
- Internal networks translated using the external interface address.

The simulated ISP Loopback address `198.51.100.1` was used to verify external connectivity.

### 6. Network Security

**Port Security** was implemented on user-facing access ports.

Configuration includes:

- Maximum of 2 secure MAC addresses per port.
- Sticky MAC address learning.
- Violation mode: Restrict.
- PortFast on end-device access ports.

## Verification and Testing

The following tests were performed to validate the network:

| Test | Result |
|---|---|
| VLAN Configuration | Successful |
| Trunk Connectivity | Successful |
| LACP EtherChannel | Successful |
| HSRP Active/Standby Operation | Successful |
| HSRP Failover and Recovery | Successful |
| OSPF Neighbor Adjacencies | Successful |
| Centralized DHCP Allocation | Successful |
| DHCP Relay Across Branches | Successful |
| DNS Name Resolution | Successful |
| HTTP Server Access | Successful |
| HQ-to-Branch Connectivity | Successful |
| NAT Overload (PAT) | Successful |
| Simulated External Connectivity | Successful |
| Port Security Configuration | Successful |

## Screenshots

The following screenshots document the network architecture, configurations, and verification results.

### 01. Full Network Topology

![Full Network Topology](screenshots/01-full-network-topology.png)

### 02. VLAN Segmentation

![VLAN Segmentation](screenshots/02-vlan-segmentation.png)

### 03. Layer 3 Core Architecture

![Layer 3 Core Architecture](screenshots/03-layer3-core-architecture.png)

### 04. LACP EtherChannel

![LACP EtherChannel](screenshots/04-lacp-etherchannel.png)

### 05. HSRP Redundancy

![HSRP Redundancy](screenshots/05-hsrp-redundancy.png)

### 06. OSPF Routing

![OSPF Routing](screenshots/06-ospf-routing.png)

### 07. Centralized DHCP

![Centralized DHCP](screenshots/07-centralized-dhcp.png)

### 08. DNS and Web Server

![DNS and Web Server](screenshots/08-dns-web-server.png)

### 09. Branch WAN Connectivity

![Branch WAN Connectivity](screenshots/09-branch-wan-connectivity.png)

### 10. NAT Overload (PAT)

![NAT Overload](screenshots/10-nat-overload-pat.png)

### 11. Port Security

![Port Security](screenshots/11-port-security.png)

### 12. End-to-End Connectivity

![End-to-End Connectivity](screenshots/12-end-to-end-connectivity.png)

## Project Files

| File / Directory | Description |
|---|---|
| `30-Complete-Enterprise-Network-Infrastructure.pkt` | Complete Cisco Packet Tracer project |
| `screenshots/` | Project screenshots and verification evidence |
| `README.md` | Project documentation |

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Networking and Routing Protocols
- Ethernet Switching Technologies

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing and implementing hierarchical enterprise networks.
- Configuring and troubleshooting Layer 2 and Layer 3 technologies.
- Implementing high availability and gateway redundancy.
- Configuring dynamic routing across multiple sites.
- Deploying centralized network services.
- Implementing NAT and basic network security.
- Testing and troubleshooting end-to-end enterprise connectivity.

## Author

**Najm Alwatary**

IT Student | Networking | Cisco CCNA

GitHub: [Najmalwatary](https://github.com/Najmalwatary)

---

*Part of the 30 Projects in 30 Days networking challenge.*