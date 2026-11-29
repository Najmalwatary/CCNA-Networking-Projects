# Project 09: IPv6 SLAAC Implementation

## Overview

This project demonstrates the implementation of Stateless Address Autoconfiguration (SLAAC) in an IPv6 network using Cisco routers.

The network consists of three separate LANs connected through a shared Ethernet WAN network. Each router provides IPv6 addressing to its local network automatically using Router Advertisement (RA) messages.

IPv6 Static Routing is configured to enable communication between all three LAN networks.

## Network Topology

The topology includes:

- 3 Cisco ISR4331 Routers (R1, R2, R3)
- 4 Cisco 2960 Switches (3 LAN switches and 1 shared WAN switch)
- 9 PCs (3 PCs per LAN)

### Network Design

| Network | IPv6 Prefix | Default Gateway | Router |
|---|---|---|---|
| LAN 1 – Administration | `2001:DB8:ACAD:1::/64` | `2001:DB8:ACAD:1::1` | R1 |
| LAN 2 – IT | `2001:DB8:ACAD:2::/64` | `2001:DB8:ACAD:2::1` | R2 |
| LAN 3 – Finance | `2001:DB8:ACAD:3::/64` | `2001:DB8:ACAD:3::1` | R3 |
| Shared WAN | `2001:DB8:ACAD:12::/64` | — | R1, R2, R3 |

## IPv6 Addressing

### Router R1

| Interface | IPv6 Address | Description |
|---|---|---|
| G0/0/0 | `2001:DB8:ACAD:1::1/64` | LAN 1 |
| G0/0/1 | `2001:DB8:ACAD:12::1/64` | Shared WAN |

### Router R2

| Interface | IPv6 Address | Description |
|---|---|---|
| G0/0/0 | `2001:DB8:ACAD:2::1/64` | LAN 2 |
| G0/0/1 | `2001:DB8:ACAD:12::2/64` | Shared WAN |

### Router R3

| Interface | IPv6 Address | Description |
|---|---|---|
| G0/0/0 | `2001:DB8:ACAD:3::1/64` | LAN 3 |
| G0/0/1 | `2001:DB8:ACAD:12::3/64` | Shared WAN |

## Technologies & Protocols

- IPv6 Addressing
- Stateless Address Autoconfiguration (SLAAC)
- Router Advertisement (RA)
- IPv6 Neighbor Discovery Protocol (NDP)
- IPv6 Static Routing
- ICMPv6
- Ethernet Switching

## Configuration

### 1. Enable IPv6 Routing

Configured on all three routers:

```cisco
ipv6 unicast-routing
```

### 2. Configure LAN Interfaces

R1:

```cisco
interface g0/0/0
 description LAN-1-ADMINISTRATION
 ipv6 address 2001:DB8:ACAD:1::1/64
 no shutdown
```

R2:

```cisco
interface g0/0/0
 description LAN-2-IT
 ipv6 address 2001:DB8:ACAD:2::1/64
 no shutdown
```

R3:

```cisco
interface g0/0/0
 description LAN-3-FINANCE
 ipv6 address 2001:DB8:ACAD:3::1/64
 no shutdown
```

### 3. Configure Shared WAN Interfaces

R1:

```cisco
interface g0/0/1
 description WAN-TO-SHARED-SWITCH
 ipv6 address 2001:DB8:ACAD:12::1/64
 no shutdown
```

R2:

```cisco
interface g0/0/1
 description WAN-TO-SHARED-SWITCH
 ipv6 address 2001:DB8:ACAD:12::2/64
 no shutdown
```

R3:

```cisco
interface g0/0/1
 description WAN-TO-SHARED-SWITCH
 ipv6 address 2001:DB8:ACAD:12::3/64
 no shutdown
```

### 4. Configure IPv6 Static Routing

R1:

```cisco
ipv6 route 2001:DB8:ACAD:2::/64 2001:DB8:ACAD:12::2
ipv6 route 2001:DB8:ACAD:3::/64 2001:DB8:ACAD:12::3
```

R2:

```cisco
ipv6 route 2001:DB8:ACAD:1::/64 2001:DB8:ACAD:12::1
ipv6 route 2001:DB8:ACAD:3::/64 2001:DB8:ACAD:12::3
```

R3:

```cisco
ipv6 route 2001:DB8:ACAD:1::/64 2001:DB8:ACAD:12::2
ipv6 route 2001:DB8:ACAD:2::/64 2001:DB8:ACAD:12::2
```

## SLAAC Implementation

All PCs are configured to obtain IPv6 addresses automatically by selecting **Auto Config** under Desktop > IP Configuration > IPv6 Configuration.

The routers advertise their local IPv6 prefixes through Router Advertisement (RA) messages.

Each PC automatically generates its own IPv6 address without requiring manual configuration or a DHCPv6 server.

## Verification & Testing

The following commands and tests were used to verify the configuration:

### Router Verification

```cisco
show ipv6 interface brief
show ipv6 interface g0/0/0
show ipv6 route
```

### PC Verification

```cmd
ipconfig
```

### Connectivity Testing

```cmd
ping <Destination-IPv6-Address>
```

Successful connectivity tests confirmed communication between the three LAN networks.

## Screenshots

### 1. Network Topology

Shows the complete IPv6 network topology, including the three LAN networks, routers, and shared WAN switch.

![Network Topology](screenshots/topology.png)

### 2. SLAAC Configuration

Demonstrates the automatic IPv6 configuration on end devices using IPv6 Auto Config.

![SLAAC Configuration](screenshots/slaac-configuration.png)

### 3. IPv6 Address Verification

Shows the IPv6 addresses automatically assigned to PCs in the three LAN networks.

![IPv6 Address Verification](screenshots/ipv6-address-verification.png)

### 4. Connectivity Tests

Demonstrates successful IPv6 connectivity between devices across different LAN networks.

![Connectivity Tests](screenshots/connectivity-tests.png)

## Project Files

```text
09-IPv6-SLAAC-Implementation/
│
├── 09-IPv6-SLAAC-Implementation.pkt
├── README.md
│
└── screenshots/
    ├── topology.png
    ├── slaac-configuration.png
    ├── ipv6-address-verification.png
    └── connectivity-tests.png
```

## Learning Outcomes

Through this project, I practiced:

- Understanding how SLAAC works in IPv6 networks.
- Configuring IPv6 routing on Cisco routers.
- Understanding Router Advertisement (RA) messages.
- Automatically assigning IPv6 addresses to end devices.
- Configuring IPv6 Static Routes.
- Establishing communication between multiple IPv6 LAN networks.

---

**Project 09 – IPv6 SLAAC Implementation**  
**Tools:** Cisco Packet Tracer  
**Focus:** IPv6 Address Autoconfiguration & Routing