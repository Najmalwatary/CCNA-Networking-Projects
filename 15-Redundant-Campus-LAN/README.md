# DAY 15 — Redundant Campus LAN

## Project Overview

This project demonstrates how to build a redundant campus LAN using three Cisco switches connected in a triangular topology.

The network is divided into two VLANs to separate departments, while trunk links allow VLAN traffic to travel between switches. Spanning Tree Protocol (STP) prevents switching loops by placing a redundant path into a blocking state.

The project also demonstrates how STP responds to a link failure by recalculating the network topology and activating an alternative path.

## Technologies Implemented

- **VLAN Configuration:** Created VLAN 10 (ADMINISTRATION) and VLAN 20 (SALES) to logically separate network departments.
- **VLAN Trunking (802.1Q):** Configured trunk links between switches to carry traffic for multiple VLANs.
- **Spanning Tree Protocol (STP):** Used STP to prevent Layer 2 switching loops and maintain network redundancy.

## Network Topology

The network consists of:

- 3 × Cisco 2960 Switches
- 6 × PCs
- 2 VLANs:
  - VLAN 10 — ADMINISTRATION
  - VLAN 20 — SALES
- Redundant inter-switch connections forming a triangular topology.

### IP Addressing

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC1 | 10 | 192.168.10.11 | 255.255.255.0 |
| PC3 | 10 | 192.168.10.12 | 255.255.255.0 |
| PC5 | 10 | 192.168.10.13 | 255.255.255.0 |
| PC2 | 20 | 192.168.20.11 | 255.255.255.0 |
| PC4 | 20 | 192.168.20.12 | 255.255.255.0 |
| PC6 | 20 | 192.168.20.13 | 255.255.255.0 |

Static IP addressing was configured on all PCs. No default gateway was required because the project focuses on communication within the same VLAN.

## Implementation Details

### 1. VLAN Configuration

Created VLAN 10 and VLAN 20 on all three switches.

Access ports were assigned to the appropriate VLANs to separate the two departments.

### 2. VLAN Trunking

Configured the inter-switch links as 802.1Q trunk ports, allowing VLAN 10 and VLAN 20 traffic to pass between switches.

### 3. Spanning Tree Protocol (STP)

Configured SW1 as the Root Bridge for both VLANs using:

```cisco
spanning-tree vlan 10,20 root primary
```

STP detected the redundant Layer 2 paths and placed one of the redundant ports into the blocking state to prevent switching loops.

## Verification and Testing

The following tests were performed:

- Verified that SW1 became the Root Bridge for VLAN 10 and VLAN 20.
- Verified STP port roles and states using `show spanning-tree vlan 10` and `show spanning-tree vlan 20`.
- Observed an Alternate Port in the Blocking state on a redundant path.
- Disconnected the link between SW3 and SW1 to simulate a link failure.
- Verified that STP recalculated the topology and selected an alternative path.
- Observed the Root Path Cost increase from 19 to 38 after the direct link failure.
- Restored the disconnected link.

## Screenshots

### 1. Network Topology

![Network Topology](screenshots/01-network-topology.png)

Shows the complete network design, including three interconnected switches, six PCs, and the redundant triangular topology.

### 2. Root Bridge Verification

![Root Bridge Verification](screenshots/02-root-bridge.png)

Shows the STP output confirming that SW1 is the Root Bridge for VLAN 10 and VLAN 20.

### 3. STP Blocking Port

![STP Blocking Port](screenshots/03-stp-blocking-port.png)

Shows the Alternate Port in the Blocking state, demonstrating how STP prevents Layer 2 switching loops.

### 4. STP Convergence After Link Failure

![STP Convergence](screenshots/04-stp-convergence.png)

Shows the updated STP topology after disconnecting a redundant link, including the recalculated Root Path Cost and the alternative path.
## Project Outcome

Successfully designed and configured a redundant campus LAN using VLANs, trunking, and STP.

The project demonstrates how STP prevents switching loops while preserving network redundancy and adapting to link failures.