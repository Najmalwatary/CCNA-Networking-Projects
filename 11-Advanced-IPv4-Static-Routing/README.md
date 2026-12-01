# 11 - Advanced IPv4 Static Routing

A practical Cisco Packet Tracer project demonstrating IPv4 static routing, Floating Static Routes, Administrative Distance, and automatic failover in a redundant multi-router network.

## Project Overview

This project implements a network consisting of four routers connected in a redundant ring topology. Each router serves a separate LAN, and multiple WAN paths provide alternative connectivity between remote networks.

The project focuses on understanding how routers select static routes, how Administrative Distance influences route selection, and how Floating Static Routes provide backup paths when primary links fail.

## Network Topology

![Network Topology](screenshots/topology.png)

**Network Components:**

| Device | Quantity | Model |
|---|---:|---|
| Routers | 4 | Cisco 2911 |
| Switches | 4 | Cisco 2960 |
| PCs | 8 | PC-PT |

**WAN Connections:**

| Connection | Router Interface | Router Interface |
|---|---|---|
| R1 - R2 | R1 G0/1 | R2 G0/1 |
| R1 - R3 | R1 G0/2 | R3 G0/1 |
| R2 - R4 | R2 G0/2 | R4 G0/1 |
| R3 - R4 | R3 G0/2 | R4 G0/2 |

Each router connects to its local LAN switch through G0/0.

## IP Addressing

### WAN Addressing

| Link | Network | First IP | Second IP |
|---|---|---|---|
| R1 - R2 | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 |
| R1 - R3 | 10.0.13.0/30 | 10.0.13.1 | 10.0.13.2 |
| R2 - R4 | 10.0.24.0/30 | 10.0.24.1 | 10.0.24.2 |
| R3 - R4 | 10.0.34.0/30 | 10.0.34.1 | 10.0.34.2 |

Subnet Mask: `255.255.255.252`

### LAN Addressing

| Router | LAN Network | Gateway |
|---|---|---|
| R1 | 192.168.10.0/24 | 192.168.10.1 |
| R2 | 192.168.20.0/24 | 192.168.20.1 |
| R3 | 192.168.30.0/24 | 192.168.30.1 |
| R4 | 192.168.40.0/24 | 192.168.40.1 |

Subnet Mask: `255.255.255.0`

### PC Addressing

| PC | IP Address | Default Gateway |
|---|---|---|
| PC0 | 192.168.10.10 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 192.168.20.1 |
| PC4 | 192.168.30.10 | 192.168.30.1 |
| PC5 | 192.168.30.11 | 192.168.30.1 |
| PC6 | 192.168.40.10 | 192.168.40.1 |
| PC7 | 192.168.40.11 | 192.168.40.1 |

## Routing Design

The network uses manually configured static routes to reach remote LAN networks.

Floating Static Routes are configured as backup paths for selected destinations.

| Route Type | Administrative Distance | Purpose |
|---|---:|---|
| Primary Static Route | 1 | Preferred path |
| Floating Static Route | 10 | Backup path |

A Floating Static Route has a higher Administrative Distance than its primary route. Therefore, it is not installed in the routing table while the primary route remains available.

## Router Configurations

### R1

```cisco
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.13.2

! Primary route to R4 LAN
ip route 192.168.40.0 255.255.255.0 10.0.12.2

! Backup route via R3
ip route 192.168.40.0 255.255.255.0 10.0.13.2 10
```

### R2

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.12.1

! Primary route to R3 LAN
ip route 192.168.30.0 255.255.255.0 10.0.12.1

! Backup route via R4
ip route 192.168.30.0 255.255.255.0 10.0.24.2 10

ip route 192.168.40.0 255.255.255.0 10.0.24.2
```

### R3

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.13.1

! Primary route to R2 LAN
ip route 192.168.20.0 255.255.255.0 10.0.13.1

! Backup route via R4
ip route 192.168.20.0 255.255.255.0 10.0.34.2 10

ip route 192.168.40.0 255.255.255.0 10.0.34.2
```

### R4

```cisco
! Primary route to R1 LAN
ip route 192.168.10.0 255.255.255.0 10.0.24.1

! Backup route via R3
ip route 192.168.10.0 255.255.255.0 10.0.34.1 10

ip route 192.168.20.0 255.255.255.0 10.0.24.1
ip route 192.168.30.0 255.255.255.0 10.0.34.1
```

## Verification and Testing

The following commands were used during configuration and verification.

```cisco
show ip interface brief
show ip route
show ip route static
show ip route 192.168.40.0
ping
traceroute
```

### End-to-End Connectivity

Connectivity was tested between PCs located in different LAN networks.

The tests confirmed successful communication between the remote networks before performing the failover test.

![Routing Table](screenshots/routing-table.png)

## Floating Static Route - Failover Test

The failover test was performed on R1 to verify automatic route selection.

### 1. Primary Route

Before the failure, R1 selected the route through R2:

```text
Routing entry for 192.168.40.0/24
Known via "static", distance 1

* 10.0.12.2
```

![Primary Route](screenshots/primary-route.png)

### 2. Simulating Link Failure

The R1-R2 WAN connection was disabled:

```cisco
configure terminal
interface g0/1
shutdown
end
```

R1 detected that the primary route was no longer available and selected the Floating Static Route through R3.

### 3. Backup Route Activation

After the link failure, the routing table showed:

```text
Routing entry for 192.168.40.0/24
Known via "static", distance 10

* 10.0.13.2
```

![Backup Route](screenshots/backup-route.png)

### 4. Link Recovery

The WAN connection was restored:

```cisco
configure terminal
interface g0/1
no shutdown
end
```

R1 automatically returned to the primary route through R2 with Administrative Distance 1.

![Failover Testing](screenshots/failover-testing.png)

**Test Result:** Floating Static Route activation and automatic recovery were successfully verified.

## Project Structure

```text
11-Advanced-IPv4-Static-Routing/
│
├── 11-Advanced-IPv4-Static-Routing.pkt
├── README.md
│
└── screenshots/
    ├── topology.png
    ├── routing-table.png
    ├── primary-route.png
    ├── backup-route.png
    └── failover-testing.png
```

## Technologies and Concepts

- Cisco Packet Tracer
- IPv4 Addressing and Subnetting
- Static Routing
- Floating Static Routes
- Administrative Distance (AD)
- Redundant Network Paths
- Automatic Failover and Recovery
- Routing Table Verification

## Project Status

**Completed Successfully**

The four-router network was configured and tested successfully. End-to-end connectivity was verified, and automatic failover was demonstrated by disabling and restoring a primary WAN connection.