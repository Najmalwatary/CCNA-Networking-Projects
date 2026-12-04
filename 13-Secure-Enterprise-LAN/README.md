# DAY 13 — Secure Enterprise LAN

## Project Overview

This project demonstrates how to secure an enterprise LAN using three Cisco network security technologies: DHCP Snooping, Port Security, and Dynamic ARP Inspection (DAI).

The network simulates a company environment with multiple access switches, a central switch, legitimate DHCP services, and a rogue DHCP server used to demonstrate DHCP protection.

The main objective is to improve Layer 2 security and protect the network against unauthorized DHCP services, unauthorized devices, and ARP-based attacks.

## Technologies Implemented

- **DHCP Snooping:** Protects the network against rogue DHCP servers by allowing DHCP server messages only through trusted interfaces.
- **Port Security:** Restricts access to switch ports by limiting the number of permitted MAC addresses and using Sticky MAC learning.
- **Dynamic ARP Inspection (DAI):** Inspects ARP packets and uses DHCP Snooping bindings to help prevent ARP spoofing attacks.

## Network Topology

The network consists of one central switch connected to three access switches. A legitimate DHCP server provides IP addresses to network clients, while a rogue DHCP server is connected to SW2 to simulate an unauthorized DHCP service.

### Network Devices

| Device | Model / Type | Role |
|---|---|---|
| SW-Core | Cisco 3560 | Core Switch |
| SW1 | Cisco 2960 | Access Switch |
| SW2 | Cisco 2960 | Access Switch |
| SW3 | Cisco 2960 | Access Switch |
| DHCP-Server | Server-PT | Legitimate DHCP Server |
| Rogue-Server | Server-PT | Unauthorized DHCP Server |
| PC1–PC7 | PC-PT | End Devices |

## IP Addressing

**Network:** `192.168.10.0/24`

| Device | IP Address | Configuration |
|---|---|---|
| DHCP-Server | 192.168.10.10 | Static |
| Rogue-Server | 192.168.10.20 | Static |
| PC1–PC7 | DHCP Assigned | Dynamic |

### DHCP Configuration

**Legitimate DHCP Server**
- Pool Name: `serverPool`
- Default Gateway: `192.168.10.1`
- DNS Server: `192.168.10.10`
- Starting IP Address: `192.168.10.100`
- Subnet Mask: `255.255.255.0`
- Maximum Users: 100

**Rogue DHCP Server**
- Pool Name: `serverPool`
- Default Gateway: `192.168.10.254`
- DNS Server: `192.168.10.20`
- Starting IP Address: `192.168.10.200`
- Subnet Mask: `255.255.255.0`
- Maximum Users: 30

## Port Connections

| From | Interface | To | Interface |
|---|---|---|---|
| SW-Core | Fa0/1 | SW1 | Fa0/24 |
| SW-Core | Fa0/2 | SW2 | Fa0/24 |
| SW-Core | Fa0/3 | SW3 | Fa0/24 |
| DHCP-Server | Fa0 | SW-Core | Fa0/10 |
| Rogue-Server | Fa0 | SW2 | Fa0/10 |
| PC1 | Fa0 | SW1 | Fa0/1 |
| PC2 | Fa0 | SW1 | Fa0/2 |
| PC3 | Fa0 | SW2 | Fa0/1 |
| PC4 | Fa0 | SW2 | Fa0/2 |
| PC5 | Fa0 | SW3 | Fa0/1 |
| PC6 | Fa0 | SW3 | Fa0/2 |
| PC7 | Fa0 | SW3 | Fa0/3 |

## Security Implementation

### 1. DHCP Snooping

DHCP Snooping was enabled on VLAN 1 across all switches.

Trusted interfaces:
- SW-Core: Fa0/1, Fa0/2, Fa0/3, Fa0/10
- SW1: Fa0/24
- SW2: Fa0/24
- SW3: Fa0/24

All end-device ports and the Rogue DHCP Server port (SW2 Fa0/10) remain untrusted.

**Verification:**

```cisco
show ip dhcp snooping
show ip dhcp snooping binding
```

The binding tables recorded legitimate DHCP assignments. PC3 and PC4 received addresses from the legitimate DHCP server rather than the rogue address pool during the verification test.

### 2. Port Security

Port Security was configured on all user-facing access ports.

| Switch | Protected Interfaces |
|---|---|
| SW1 | Fa0/1–Fa0/2 |
| SW2 | Fa0/1–Fa0/2 |
| SW3 | Fa0/1–Fa0/3 |

**Configuration:**

```cisco
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
```

This configuration allows one learned MAC address per access port, automatically learns and secures the MAC address, and restricts traffic from violating devices.

**Verification:**

```cisco
show port-security
show port-security address
```

Sticky MAC addresses were successfully learned on the tested access ports.

### 3. Dynamic ARP Inspection (DAI)

DAI was enabled on VLAN 1 across the core and access switches.

**Core Switch trusted interfaces:**
- Fa0/1
- Fa0/2
- Fa0/3
- Fa0/10

**Access Switch trusted interface:**
- Fa0/24 on SW1, SW2, and SW3

User-facing ports and the Rogue DHCP Server port remain untrusted.

**Configuration:**

```cisco
ip arp inspection vlan 1
```

Trusted uplink interfaces were configured using:

```cisco
interface fastEthernet 0/24
 ip arp inspection trust
```

On SW-Core, the corresponding trusted interfaces were configured individually.

**Verification:**

```cisco
show ip arp inspection
show ip arp inspection interfaces
show ip arp inspection statistics
```

DAI was reported as Active on VLAN 1 across the switches. Legitimate connectivity tests succeeded.

**Packet Tracer Limitation:** The DAI statistics counters remained at zero during the connectivity tests. Therefore, successful ARP spoofing detection and packet drops were not conclusively demonstrated in this simulation.

## Testing and Verification

| Test | Result |
|---|---|
| Legitimate DHCP address assignment | Successful |
| Rogue DHCP server simulation | Successfully demonstrated before protection |
| DHCP Snooping configuration | Verified |
| DHCP Snooping bindings | Verified |
| Sticky MAC learning | Verified on tested ports |
| Port Security configuration | Verified |
| DAI operational status | Active |
| Connectivity to legitimate DHCP server | Successful |
| DAI packet inspection counters | Remained at zero |

## Screenshots

The following screenshots document the network topology and the configuration and verification of the three security technologies implemented in this project.

### 1. Network Topology

Complete enterprise LAN topology showing the core switch, three access switches, legitimate DHCP server, rogue DHCP server, and connected end devices.

![Network Topology](screenshots/01-Network-Topology.png)

### 2. DHCP Snooping

DHCP Snooping verification showing trusted and untrusted interfaces, along with the DHCP binding table containing legitimate client assignments.

![DHCP Snooping](screenshots/02-DHCP-Snooping.png)

### 3. Port Security

Port Security verification showing the configured security settings, maximum allowed MAC addresses, violation mode, and learned Sticky MAC addresses on tested access ports.

![Port Security](screenshots/03-Port-Security.png)

### 4. Dynamic ARP Inspection

DAI verification showing its operational status on VLAN 1 and the trusted and untrusted interface configuration across the network.

![Dynamic ARP Inspection](screenshots/04-Dynamic-ARP-Inspection.png)

## Key Learning Outcomes

- Understanding Layer 2 security mechanisms.
- Preventing unauthorized DHCP server activity.
- Securing access ports through MAC address restrictions.
- Understanding how DHCP Snooping supports Dynamic ARP Inspection.
- Configuring trusted and untrusted switch interfaces.
- Verifying network security configurations using Cisco IOS commands.

## Project File

`Secure-Enterprise-LAN.pkt`

---

**Project 13 of 30 — Networking Projects Challenge**
