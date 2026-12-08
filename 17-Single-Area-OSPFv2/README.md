# DAY 17 — Single-Area OSPFv2 Configuration

## Project Overview

This project demonstrates the implementation of **Single-Area OSPFv2** in a network consisting of six Cisco routers distributed across Headquarters and Data Service networks.

OSPF is configured using a single backbone area (Area 0) to enable dynamic routing and exchange network information between all participating routers.

The project also demonstrates OSPF optimization, DR/BDR election, passive interfaces, and default route propagation.

## Network Topology

The network consists of:

- **6 Cisco Routers** distributed across two main network sections:
  - Headquarters
  - Data Service
- Multiple LAN segments connecting end devices.
- An ISP connection through BC-1.
- An Internet Server connected to the ISP network.

## Packet Tracer Project File

The Packet Tracer activity file is included in this repository:

[Download Single-Area OSPFv2 Configuration.pka](Single-Area%20OSPFv2%20Configuration.pka)

## Technologies & Concepts Implemented

- Single-Area OSPFv2 (Area 0).
- OSPF Process ID 10.
- OSPF Router ID Configuration.
- OSPF Network Statements and Interface-Based Activation.
- Passive Interface Configuration.
- DR and BDR Election.
- OSPF Interface Priority.
- OSPF Cost Manipulation.
- OSPF Reference Bandwidth Configuration.
- Hello and Dead Interval Modification.
- Static Default Route Configuration.
- OSPF Default Route Propagation.

## Key Configuration Details

### 1. OSPF Routing

Configured OSPF Process ID 10 on all six routers, using Area 0 to establish dynamic routing throughout the network.

### 2. Router IDs

Configured the following Router IDs on the Data Service routers:

| Router | Router ID |
|---|---|
| BC-1 | 6.6.6.6 |
| BC-2 | 5.5.5.5 |
| BC-3 | 4.4.4.4 |

### 3. DR and BDR Election

Configured OSPF priority on BC-1 to ensure it becomes the Designated Router (DR) on the shared multiaccess network.

Final election result:

| Router | OSPF Role |
|---|---|
| BC-1 | DR |
| BC-2 | BDR |
| BC-3 | DROTHER |

### 4. OSPF Cost Optimization

- Reference bandwidth configured to 10,000 Mbps.
- Gigabit Ethernet interface cost set to 10.
- P2P-1 Serial 0/1/1 cost manually set to 50.

### 5. Hello and Dead Intervals

Modified the OSPF timers on the connection between P2P-1 and BC-1:

- Hello Interval: 20 seconds.
- Dead Interval: 80 seconds.

### 6. Default Route Propagation

Configured a static default route on BC-1 toward the ISP and used OSPF to advertise the default route to the other routers in the network.

### 7. Passive Interfaces

Configured passive interfaces on LAN-facing and ISP-facing interfaces where OSPF Hello messages were not required, while maintaining OSPF adjacencies on routing links.

## Verification & Testing

The following commands were used to verify the configuration:

| Command | Purpose |
|---|---|
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip ospf interface` | Inspect OSPF interface parameters |
| `show ip protocols` | Verify OSPF process settings |
| `show ip route` | Inspect routing table and default route |
| `show ip route ospf` | Verify OSPF-learned routes |
| `show ip ospf` | Inspect OSPF process information |

### Verification Results

- OSPF neighbor adjacencies successfully reached the FULL state.
- BC-1 successfully became the DR.
- BC-2 successfully became the BDR.
- BC-3 operated as DROTHER.
- OSPF routes were successfully exchanged between the network sections.
- The default route was successfully advertised from BC-1 and received by Headquarters routers.
- Packet Tracer assessment confirmed the required configuration.

## Screenshots

### Network Topology
![Network Topology](screenshots/topology.png)

### OSPF Neighbor Relationships
![OSPF Neighbors](screenshots/ospf-neighbors.png)

### DR and BDR Election
![DR and BDR Election](screenshots/dr-bdr-election.png)

### Default Route Propagation
![Default Route](screenshots/default-route.png)

### Packet Tracer Assessment
![Assessment Results](screenshots/assessment.png)

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Learning Outcomes

Through this project, I gained practical experience in configuring and verifying OSPFv2 in a multi-router network, controlling DR/BDR election, optimizing routing costs, managing OSPF timers, and distributing a default route across a single-area OSPF domain.

---

**Project 17 of 30 — CCNA Networking Projects Challenge**