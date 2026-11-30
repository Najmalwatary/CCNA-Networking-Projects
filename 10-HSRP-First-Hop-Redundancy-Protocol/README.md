# Project 10: HSRP – First Hop Redundancy Protocol

## Overview

This project demonstrates the implementation of **Hot Standby Router Protocol (HSRP)** to provide first-hop redundancy in a local network.

Two routers are configured as an HSRP group, sharing a virtual IP address that serves as the default gateway for all end devices.

R1 is configured as the **Active Router** with a higher priority, while R2 operates as the **Standby Router**. If the Active Router becomes unavailable, the Standby Router automatically takes over the gateway role.

## Network Topology

The network consists of:

- 2 Cisco 2911 Routers (R1 and R2)
- 1 Cisco 2960 Switch
- 4 PCs
- 1 LAN subnet: `192.168.10.0/24`

## IP Addressing

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.2/24 | — |
| R2 | G0/0 | 192.168.10.3/24 | — |
| PC0 | FastEthernet0 | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.10.12/24 | 192.168.10.1 |
| PC3 | FastEthernet0 | 192.168.10.13/24 | 192.168.10.1 |

### HSRP Virtual IP

`192.168.10.1`

This virtual IP address is configured as the default gateway for all PCs.

## Technologies & Concepts

- First Hop Redundancy Protocol (FHRP)
- Hot Standby Router Protocol (HSRP)
- Active and Standby Router Roles
- HSRP Priority
- HSRP Preemption
- Virtual IP Address
- Gateway Redundancy and Failover

## HSRP Configuration

### R1 – Active Router

```cisco
interface g0/0
 ip address 192.168.10.2 255.255.255.0
 standby 1 ip 192.168.10.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
```

### R2 – Standby Router

```cisco
interface g0/0
 ip address 192.168.10.3 255.255.255.0
 standby 1 ip 192.168.10.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
```

## Verification & Testing

The following tests were performed successfully:

1. Verified HSRP configuration and router roles using `show standby brief`.
2. Confirmed that R1 became the Active Router and R2 became the Standby Router.
3. Verified connectivity by pinging the virtual IP address `192.168.10.1` from a PC.
4. Shut down R1's interface to simulate an Active Router failure.
5. Confirmed that R2 automatically transitioned to the Active state.
6. Restored R1's interface and verified that it reclaimed the Active role due to HSRP preemption.

### Verification Commands

```cisco
show standby brief
show standby
```

## Screenshots

### 1. Network Topology

Shows the complete network topology, including two routers, one switch, and four PCs.

![Network Topology](screenshots/topology.png)

### 2. HSRP Configuration

Shows the HSRP configuration on both routers, including the virtual IP address, priority, and preemption settings.

![HSRP Configuration](screenshots/hsrp-configuration.png)

### 3. HSRP Verification

Displays the Active and Standby router roles and the shared virtual IP address.

![HSRP Verification](screenshots/hsrp-verification.png)

### 4. Failover Testing

Demonstrates automatic failover to R2 when R1 becomes unavailable, followed by R1 reclaiming the Active role after recovery.

![Failover Testing](screenshots/failover-testing.png)

## Project Files

| File / Folder | Description |
|---|---|
| `10-HSRP-First-Hop-Redundancy-Protocol.pkt` | Cisco Packet Tracer project file |
| `screenshots/` | Project screenshots and verification results |
| `README.md` | Project documentation |

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the role of First Hop Redundancy Protocols (FHRP) in network availability.
- Configuring HSRP between two routers.
- Understanding Active and Standby router roles.
- Configuring HSRP priority and preemption.
- Implementing a virtual IP address as a shared default gateway.
- Testing automatic gateway failover when the Active Router becomes unavailable.
- Understanding how preemption allows a higher-priority router to reclaim the Active role after recovery.

## Project Status

**Completed Successfully**

The HSRP implementation, gateway redundancy, failover, and preemption tests were completed successfully.