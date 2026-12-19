# DAY 28 — Enterprise Network Infrastructure

## Project Overview

This project demonstrates the design and implementation of a redundant enterprise network infrastructure using Cisco Packet Tracer.

The network represents a medium-sized organization with six departments, a centralized server network, redundant distribution and core layers, and multiple mechanisms for availability, traffic management, and network security.

The infrastructure is designed using a hierarchical network architecture consisting of Access, Distribution, and Core layers.

## Network Topology

The network contains **38 devices**:

- 2 Core Multilayer Switches (Cisco 3560)
- 2 Distribution Multilayer Switches (Cisco 3560)
- 6 Access Switches (Cisco 2960)
- 24 PCs distributed across six departments
- 4 Dedicated Servers

### Network Architecture

- **Core Layer:** Provides Layer 3 connectivity and routing between the core and distribution layers.
- **Distribution Layer:** Handles inter-VLAN routing, HSRP gateway redundancy, DHCP relay, and spanning-tree management.
- **Access Layer:** Connects end-user devices and applies access-layer security policies.
- **Server Network:** Hosts centralized DHCP, DNS, Web, and File services.

## VLAN and IP Addressing Scheme

| VLAN ID | Department / Network | Network Address | Default Gateway |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Human Resources | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Finance | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Marketing | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Customer Service | 192.168.60.0/24 | 192.168.60.1 |
| 70 | Servers | 192.168.70.0/24 | 192.168.70.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

## Server Configuration

The server network uses VLAN 70.

| Server | IP Address | Purpose |
|---|---|---|
| SERVER-DHCP | 192.168.70.10 | Dynamic IP Address Assignment |
| SERVER-DNS | 192.168.70.11 | Domain Name Resolution |
| SERVER-WEB | 192.168.70.12 | Web Hosting |
| SERVER-FILE | 192.168.70.13 | File Services |

All servers use the following settings:

- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.70.1`

## Technologies Implemented

### 1. VLAN Segmentation

Created eight VLANs to separate departments, servers, and network management traffic.

### 2. Inter-VLAN Routing

Configured Layer 3 Switch Virtual Interfaces (SVIs) on the distribution switches to enable communication between VLANs.

### 3. EtherChannel with LACP

Implemented Link Aggregation Control Protocol (LACP) to combine redundant physical links into logical Port-channel interfaces.

- Core-to-Core EtherChannel
- Distribution-to-Distribution EtherChannel

### 4. HSRP Gateway Redundancy

Configured Hot Standby Router Protocol (HSRP) on both distribution switches.

- DIST-SW1 is the preferred active gateway for VLANs 10, 30, 50, 70, and 99.
- DIST-SW2 is the preferred active gateway for VLANs 20, 40, and 60.
- Each VLAN uses a virtual gateway address ending in `.1`.
- HSRP preemption is enabled.

### 5. Spanning Tree Protocol

Implemented Rapid PVST+ to prevent Layer 2 switching loops.

Configured primary and secondary root bridge roles across the VLANs to distribute spanning-tree responsibilities between the distribution switches.

### 6. DHCP and DHCP Relay

Configured centralized DHCP services to automatically assign IP addresses to client devices.

Configured `ip helper-address` on the distribution-layer SVIs to forward DHCP requests from client VLANs to the DHCP server.

### 7. Static Routing

Configured Layer 3 connectivity between the core and distribution layers using routed interfaces.

Implemented primary and floating static routes with different administrative distances to provide alternative paths.

### 8. Access-Layer Security

Implemented the following security mechanisms on access switch ports:

- Port Security
- Sticky MAC Address Learning
- Maximum of One Secure MAC Address
- Shutdown Violation Mode
- PortFast
- BPDU Guard

### 9. Server Network Services

Prepared a centralized server segment for:

- DHCP
- DNS
- Web
- File Services

## Verification and Testing

The network was tested using Cisco Packet Tracer.

| Test | Result |
|---|---|
| DHCP Address Assignment | Successful |
| Inter-VLAN Communication | Successful |
| Administration to IT | Successful |
| Administration to HR | Successful |
| Administration to Finance | Successful |
| Administration to Marketing | Successful |
| Administration to Customer Service | Successful |
| Connectivity to DHCP Server | Successful |
| Connectivity to DNS Server | Successful |
| Connectivity to Web Server | Successful |
| Connectivity to File Server | Successful |

Initial ping requests may time out while ARP resolution takes place. Subsequent requests confirmed successful connectivity.

## Screenshots

### 1. Complete Network Topology
Complete enterprise network topology showing the Core, Distribution, and Access layers, including all connected PCs and servers.

![Network Topology](screenshots/01-network-topology.png)

### 2. VLAN Configuration
VLAN configuration showing the department, server, and management VLANs.

![VLAN Configuration](screenshots/02-vlan-configuration.png)

### 3. Core Layer EtherChannel
LACP EtherChannel configuration between the two Core switches, demonstrating successful Layer 3 link aggregation.

![Core EtherChannel](screenshots/03-core-etherchannel.png)

### 4. Distribution Layer EtherChannel
LACP EtherChannel configuration between the two Distribution switches, demonstrating successful Layer 2 link aggregation.

![Distribution EtherChannel](screenshots/04-distribution-etherchannel.png)

### 5. HSRP Configuration
HSRP configuration showing virtual gateway addresses and active/standby gateway roles across VLANs.

![HSRP Configuration](screenshots/05-hsrp-configuration.png)

### 6. Spanning Tree Configuration
Rapid PVST+ configuration showing the root bridge and spanning-tree port roles for VLAN 10.

![Spanning Tree](screenshots/06-spanning-tree.png)

### 7. DHCP Address Assignment
Successful automatic IP address assignment to an Administration department client using the centralized DHCP server.

![DHCP Assignment](screenshots/07-dhcp-assignment.png)

### 8. Inter-VLAN Connectivity
Successful connectivity tests between client devices in different departmental VLANs.

![Inter-VLAN Connectivity](screenshots/08-inter-vlan-connectivity.png)

### 9. Server Connectivity
Successful connectivity tests between the Administration network and the centralized DHCP, DNS, Web, and File servers.

![Server Connectivity](screenshots/09-server-connectivity.png)

### 10. Access-Layer Security
Port Security verification showing the security configuration applied to an access switch port.

![Port Security](screenshots/10-port-security.png)
## Project Objectives

- Design a hierarchical enterprise network.
- Segment departments using VLANs.
- Enable communication between different VLANs.
- Implement gateway redundancy using HSRP.
- Improve link availability using EtherChannel.
- Prevent Layer 2 loops using Rapid PVST+.
- Provide centralized DHCP and server services.
- Apply basic access-layer security.
- Implement redundant Layer 3 routing paths.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs and 802.1Q Trunking
- Inter-VLAN Routing
- LACP EtherChannel
- HSRP
- Rapid PVST+
- DHCP and DHCP Relay
- Static and Floating Static Routing
- Port Security

## Conclusion

This project demonstrates the implementation of a multi-layer enterprise network with departmental segmentation, redundant network paths, centralized services, and access-layer security.

It brings together multiple switching, routing, redundancy, and security technologies to create a scalable and resilient network infrastructure.

**Project:** 28/30 — Enterprise Network Infrastructure  
**Platform:** Cisco Packet Tracer