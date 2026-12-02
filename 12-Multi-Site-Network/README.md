# Project 12: Multi-Site Enterprise Network

## Overview

This project demonstrates the design and implementation of a multi-site enterprise network using Cisco Packet Tracer.

The network consists of three interconnected branches, each containing a router, a switch, and four end devices.

Each branch is divided into two departments: Administration and Sales. VLANs are used to logically separate these departments, while Router-on-a-Stick provides Inter-VLAN Routing.

DHCP is configured on each router to automatically assign IP addresses to local devices, and Static Routing enables communication between the three branches.

The main objective is to build a functional enterprise network that supports communication between different VLANs and remote branch networks.

## Network Topology

The network consists of three branches connected through a linear router topology.

- Branch 1: R1, SW1, and four PCs.
- Branch 2: R2, SW2, and four PCs.
- Branch 3: R3, SW3, and four PCs.

Branch 2 acts as the intermediate routing point between Branch 1 and Branch 3.

### Topology Diagram

```mermaid
flowchart TB
    subgraph B1["Branch 1"]
        R1["R1 - Cisco 2911"]
        SW1["SW1 - Cisco 2960"]
        PC1["PC1 - PC2<br/>VLAN 10"]
        PC2["PC3 - PC4<br/>VLAN 20"]
        R1 ---|"802.1Q Trunk"| SW1
        SW1 --- PC1
        SW1 --- PC2
    end

    subgraph B2["Branch 2 - Main Branch"]
        R2["R2 - Cisco 2911"]
        SW2["SW2 - Cisco 2960"]
        PC3["PC5 - PC6<br/>VLAN 30"]
        PC4["PC7 - PC8<br/>VLAN 40"]
        R2 ---|"802.1Q Trunk"| SW2
        SW2 --- PC3
        SW2 --- PC4
    end

    subgraph B3["Branch 3"]
        R3["R3 - Cisco 2911"]
        SW3["SW3 - Cisco 2960"]
        PC5["PC9 - PC10<br/>VLAN 50"]
        PC6["PC11 - PC12<br/>VLAN 60"]
        R3 ---|"802.1Q Trunk"| SW3
        SW3 --- PC5
        SW3 --- PC6
    end

    R1 <-->|"10.0.12.0/30"| R2
    R2 <-->|"10.0.23.0/30"| R3
```

### Network Topology Screenshot

![Multi-Site Network Topology](screenshots/topology.png)

## Network Devices

| Device | Model | Quantity |
|---|---|---:|
| Routers | Cisco 2911 | 3 |
| Switches | Cisco 2960-24TT | 3 |
| End Devices | PC-PT | 12 |

## VLAN Configuration

Each branch uses two VLANs to separate Administration and Sales departments.

| Branch | VLAN ID | VLAN Name | Assigned Ports |
|---|---:|---|---|
| Branch 1 | 10 | ADMINISTRATION | Fa0/1–2 |
| Branch 1 | 20 | SALES | Fa0/3–4 |
| Branch 2 | 30 | ADMINISTRATION | Fa0/1–2 |
| Branch 2 | 40 | SALES | Fa0/3–4 |
| Branch 3 | 50 | ADMINISTRATION | Fa0/1–2 |
| Branch 3 | 60 | SALES | Fa0/3–4 |

All switches use GigabitEthernet0/1 as an 802.1Q trunk connection to their respective routers.

### Trunk Configuration

| Switch | Trunk Interface | Allowed VLANs |
|---|---|---|
| SW1 | G0/1 | 10, 20 |
| SW2 | G0/1 | 30, 40 |
| SW3 | G0/1 | 50, 60 |

### VLAN Configuration Screenshot

![VLAN Configuration](screenshots/vlan-configuration.png)

### Trunk Configuration Screenshot

![Trunk Configuration](screenshots/trunk-configuration.png)

## IP Addressing Scheme

### LAN Networks

Each VLAN has its own /24 IPv4 network.

| Branch | VLAN | Network Address | Default Gateway |
|---|---:|---|---|
| Branch 1 | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Branch 1 | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Branch 2 | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Branch 2 | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Branch 3 | 50 | 192.168.50.0/24 | 192.168.50.1 |
| Branch 3 | 60 | 192.168.60.0/24 | 192.168.60.1 |

### Router Interface Addressing

Router-on-a-Stick is implemented using subinterfaces on GigabitEthernet0/0.

| Router | Interface | IP Address | Purpose |
|---|---|---|---|
| R1 | G0/0.10 | 192.168.10.1/24 | VLAN 10 Gateway |
| R1 | G0/0.20 | 192.168.20.1/24 | VLAN 20 Gateway |
| R1 | G0/1 | 10.0.12.1/30 | WAN to R2 |
| R2 | G0/0.30 | 192.168.30.1/24 | VLAN 30 Gateway |
| R2 | G0/0.40 | 192.168.40.1/24 | VLAN 40 Gateway |
| R2 | G0/1 | 10.0.12.2/30 | WAN to R1 |
| R2 | G0/2 | 10.0.23.1/30 | WAN to R3 |
| R3 | G0/0.50 | 192.168.50.1/24 | VLAN 50 Gateway |
| R3 | G0/0.60 | 192.168.60.1/24 | VLAN 60 Gateway |
| R3 | G0/1 | 10.0.23.2/30 | WAN to R2 |

### WAN Link Addressing

Point-to-Point links use /30 subnet masks to provide two usable IPv4 addresses per connection.

| Connection | Network | First Router | Second Router |
|---|---|---|---|
| R1 - R2 | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 |
| R2 - R3 | 10.0.23.0/30 | 10.0.23.1 | 10.0.23.2 |

## Inter-VLAN Routing

Router-on-a-Stick is configured on all three routers.

Each router uses two subinterfaces on its GigabitEthernet0/0 physical interface.

Each subinterface is configured with:

- 802.1Q VLAN encapsulation.
- An IPv4 address serving as the VLAN default gateway.

This allows devices in different VLANs within the same branch to communicate through their local router.

## DHCP Configuration

Each router operates as a DHCP server for its local branch.

A total of six DHCP pools were configured, one for each VLAN.

| Router | DHCP Pool | Network | Default Gateway |
|---|---|---|---|
| R1 | BR1-VLAN10 | 192.168.10.0/24 | 192.168.10.1 |
| R1 | BR1-VLAN20 | 192.168.20.0/24 | 192.168.20.1 |
| R2 | BR2-VLAN30 | 192.168.30.0/24 | 192.168.30.1 |
| R2 | BR2-VLAN40 | 192.168.40.0/24 | 192.168.40.1 |
| R3 | BR3-VLAN50 | 192.168.50.0/24 | 192.168.50.1 |
| R3 | BR3-VLAN60 | 192.168.60.0/24 | 192.168.60.1 |

The first ten IP addresses in each subnet were excluded from DHCP allocation to reserve them for infrastructure and static assignments.

Each DHCP pool provides:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server: 8.8.8.8

All 12 PCs successfully obtained their IPv4 configurations automatically through DHCP.

### DHCP Assignment Screenshot

![DHCP Assignment](screenshots/dhcp-assignment.png)

## Static Routing Configuration

Static Routing was configured on all three routers to enable communication between remote branch networks.

### R1 Static Routes

R1 uses R2 (10.0.12.2) as the next hop to reach all networks in Branch 2 and Branch 3.

| Destination Network | Next Hop |
|---|---|
| 192.168.30.0/24 | 10.0.12.2 |
| 192.168.40.0/24 | 10.0.12.2 |
| 192.168.50.0/24 | 10.0.12.2 |
| 192.168.60.0/24 | 10.0.12.2 |

### R2 Static Routes

R2 uses R1 to reach Branch 1 and R3 to reach Branch 3.

| Destination Network | Next Hop |
|---|---|
| 192.168.10.0/24 | 10.0.12.1 |
| 192.168.20.0/24 | 10.0.12.1 |
| 192.168.50.0/24 | 10.0.23.2 |
| 192.168.60.0/24 | 10.0.23.2 |

### R3 Static Routes

R3 uses R2 (10.0.23.1) as the next hop to reach all networks in Branch 1 and Branch 2.

| Destination Network | Next Hop |
|---|---|
| 192.168.10.0/24 | 10.0.23.1 |
| 192.168.20.0/24 | 10.0.23.1 |
| 192.168.30.0/24 | 10.0.23.1 |
| 192.168.40.0/24 | 10.0.23.1 |

All remote LAN networks are reachable through their respective next-hop routers.

## Connectivity Testing

Connectivity tests were performed to verify communication within VLANs, between VLANs, and across different branches.

| Test | Source | Destination | Result |
|---|---|---|---|
| Same VLAN | PC1 | PC2 | Successful |
| Inter-VLAN - Branch 1 | PC1 | PC3 | Successful |
| Branch 1 to Branch 2 | PC1 | PC5 | Successful |
| Branch 1 to Branch 3 | PC1 | PC9 | Successful |
| Inter-VLAN - Branch 2 | PC5 | PC7 | Successful |
| Inter-VLAN - Branch 3 | PC9 | PC11 | Successful |

All listed connectivity tests completed successfully.

### Connectivity Testing Screenshot

![Connectivity Testing](screenshots/connectivity-test.png)

## Verification Commands

The following Cisco IOS commands were used to verify network configuration and operation.

### VLAN and Trunk Verification

```cisco
show vlan brief
show interfaces trunk
```

### Interface Verification

```cisco
show ip interface brief
```

### Routing Table Verification

```cisco
show ip route
```

### DHCP Verification

```cisco
show ip dhcp pool
show ip dhcp binding
```

### Connectivity Verification

```cisco
ping <destination-ip>
```

## Technologies Used

- Cisco Packet Tracer
- VLANs
- 802.1Q Trunking
- Router-on-a-Stick
- DHCPv4
- Static Routing
- IPv4 Addressing
- Subnetting (/24 and /30)

## Project Files

```text
12-Multi-Site-Network/
│
├── README.md
├── Multi-Site-Network.pkt
│
└── screenshots/
    ├── topology.png
    ├── vlan-configuration.png
    ├── trunk-configuration.png
    ├── dhcp-assignment.png
    └── connectivity-test.png
```

## Conclusion

This project demonstrates the implementation of a multi-site enterprise network using VLAN segmentation, DHCP, and Static Routing.

By combining these technologies, the network provides logical department separation, automatic IP address allocation, Inter-VLAN communication, and connectivity between three geographically separated branches.

Successful connectivity tests confirmed that devices across all six VLANs can communicate through the configured routing infrastructure.