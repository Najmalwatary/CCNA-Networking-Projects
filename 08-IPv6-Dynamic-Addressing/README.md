# Project 08: IPv6 Dynamic Addressing – Stateless & Stateful DHCPv6 with Relay Agent

## Overview

This project demonstrates how to automate IPv6 host configuration across local and remote networks in Cisco Packet Tracer by combining **Stateless DHCPv6**, **Stateful DHCPv6**, and **DHCPv6 Relay Agent** in a single topology.

In this lab:

- **PC0 (LAN 1)** is designed to obtain its IPv6 address automatically through **SLAAC** (Stateless Address Autoconfiguration), while receiving additional network parameters, including DNS and domain name, from `R1` using **Stateless DHCPv6** (`O-flag`).
- **PC1 (LAN 2)**, located behind `R2`, is designed to obtain both its IPv6 address and additional network parameters dynamically from the centralized **Stateful DHCPv6** pool configured on `R1` (`M-flag`) through a **DHCPv6 Relay Agent** on `R2`.

**Implementation Note:** The DHCPv6 Relay functionality encountered a limitation in the Cisco Packet Tracer simulation environment. The issue and its testing status are documented in the Known Limitations section.

## Objectives

- Enable IPv6 routing (`ipv6 unicast-routing`) and configure Global Unicast and Link-Local addresses.
- Configure a **Stateless DHCPv6** pool on `R1` and enable the `ipv6 nd other-config-flag` (O-flag) on `GigabitEthernet0/0/1`.
- Configure a **Stateful DHCPv6** pool on `R1` with an address prefix, DNS server, and domain name.
- Understand the configuration and operation of a **DHCPv6 Relay Agent** using `ipv6 dhcp relay destination`, and investigate its implementation limitations in the Packet Tracer environment.
- Configure IPv6 static default routes (`::/0`) for end-to-end reachability.
- Verify DHCPv6 address bindings, IPv6 interface settings, routing tables, and network connectivity where supported by the simulation.

## Devices Used

- 2x Cisco ISR 4331 Routers (`R1`, `R2`).
- 2x Cisco Catalyst 2960-24TT Switches (`Switch0`, `Switch1`).
- 2x End Devices / PCs (`PC0`, `PC1`).
- Cisco Packet Tracer.

---

## Network Topology & IPv6 Addressing Plan

### 1. Router Interfaces

| Device | Interface | IPv6 Global Unicast Address | Link-Local Address | Role / ND Flag |
|---|---|---|---|---|
| **R1** | `GigabitEthernet0/0/1` | `2001:db8:acad:1::1/64` | `fe80::1` | LAN 1 Gateway (Stateless DHCPv6 / O-flag) |
| **R1** | `GigabitEthernet0/0/0` | `2001:db8:acad:2::1/64` | `fe80::1` | Transit Link to R2 |
| **R2** | `GigabitEthernet0/0/0` | `2001:db8:acad:2::2/64` | `fe80::2` | Transit Link to R1 |
| **R2** | `GigabitEthernet0/0/1` | `2001:db8:acad:3::1/64` | `fe80::1` | LAN 2 Gateway (DHCPv6 Relay / M-flag) |

### 2. DHCPv6 Pools (Configured on `R1`)

| Pool Name | Mode | Address Prefix | DNS Server | Domain Name | Target Network |
|---|---|---|---|---|---|
| **R1-STATELESS** | Stateless | Assigned via SLAAC | `2001:db8:acad::254` | `STATELESS.com` | `2001:db8:acad:1::/64` |
| **R2-STATEFUL** | Stateful | `2001:db8:acad:3:aaaa::/80` | `2001:db8:acad::254` | `STATEFUL.com` | `2001:db8:acad:3::/64` |

---

## Device Configuration

### 1. Router `R1` (Stateless & Stateful DHCPv6 Server)

```cisco
enable
configure terminal

hostname R1
no ip domain-lookup
service password-encryption
enable secret class
banner motd #Unauthorized access is strictly prohibited.#

line con 0
 password cisco
 logging synchronous
 login
exit

line vty 0 4
 password cisco
 login
exit

ipv6 unicast-routing

ipv6 dhcp pool R1-STATELESS
 dns-server 2001:db8:acad::254
 domain-name STATELESS.com
exit

ipv6 dhcp pool R2-STATEFUL
 address prefix 2001:db8:acad:3:aaaa::/80
 dns-server 2001:db8:acad::254
 domain-name STATEFUL.com
exit

interface gigabitEthernet 0/0/0
 description Link to R2
 ipv6 address 2001:db8:acad:2::1/64
 ipv6 address fe80::1 link-local
 ipv6 dhcp server R2-STATEFUL
 no shutdown
exit

interface gigabitEthernet 0/0/1
 description LAN 1 - Stateless DHCPv6
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
 ipv6 nd other-config-flag
 ipv6 dhcp server R1-STATELESS
 no shutdown
exit

ipv6 route ::/0 2001:db8:acad:2::2

end
copy running-config startup-config
```

### 2. Router `R2` (DHCPv6 Relay Agent – Intended Configuration)

```cisco
enable
configure terminal

hostname R2
no ip domain-lookup
service password-encryption
enable secret class
banner motd #Unauthorized access is strictly prohibited.#

line con 0
 password cisco
 logging synchronous
 login
exit

line vty 0 4
 password cisco
 login
exit

ipv6 unicast-routing

interface gigabitEthernet 0/0/0
 description Link to R1
 ipv6 address 2001:db8:acad:2::2/64
 ipv6 address fe80::2 link-local
 no shutdown
exit

interface gigabitEthernet 0/0/1
 description LAN 2 - DHCPv6 Relay
 ipv6 address 2001:db8:acad:3::1/64
 ipv6 address fe80::1 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:db8:acad:2::1 g0/0/0
 no shutdown
exit

ipv6 route ::/0 2001:db8:acad:2::1

end
copy running-config startup-config
```

**Configuration Note:** The DHCPv6 Relay command above represents the intended configuration. It was rejected by the simulated IOS in the Packet Tracer environment, so it should not be considered an active or verified configuration on R2.

---

## Key Concepts

- **Stateless DHCPv6 (`ipv6 nd other-config-flag`):** Sets the **O-flag** in ICMPv6 Router Advertisement (RA) messages. Clients generate their own IPv6 addresses using SLAAC and contact the DHCPv6 server only to obtain additional parameters, such as DNS server and domain name.

- **Stateful DHCPv6 (`ipv6 nd managed-config-flag`):** Sets the **M-flag** in RA messages, instructing clients to obtain their IPv6 addresses and additional network parameters through the DHCPv6 server.

- **DHCPv6 Relay Agent (`ipv6 dhcp relay destination`):** Forwards DHCPv6 messages from a local subnet (`LAN 2`) to a remote DHCPv6 server (`2001:db8:acad:2::1`), allowing clients to obtain IPv6 configuration without requiring a DHCPv6 server on their local network.

- **IPv6 Static Default Route (`::/0`):** Provides a default path for IPv6 traffic to reach remote networks through the neighboring router.

---

## Verification and Connectivity Testing

### 1. DHCPv6 Pool Verification (`R1`)

```cisco
show ipv6 dhcp pool
```

Displays the configured DHCPv6 pools, including address allocation prefixes and additional network parameters.

### 2. DHCPv6 Bindings Verification (`R1`)

```cisco
show ipv6 dhcp binding
```

Displays active DHCPv6 address bindings allocated to clients through Stateful DHCPv6.

**Note:** PC0 uses SLAAC to generate its own IPv6 address, so its SLAAC address is not expected to appear in the DHCPv6 binding table.

### 3. O-flag Verification (`R1`)

```cisco
show ipv6 interface gigabitEthernet 0/0/1
```

Checks the Router Advertisement settings on LAN 1 and verifies the Stateless DHCPv6 configuration.

### 4. M-flag Verification (`R2`)

```cisco
show ipv6 interface gigabitEthernet 0/0/1
```

Checks the Router Advertisement settings on LAN 2 and verifies that the Managed Configuration flag is enabled.

### 5. IPv6 Routing Table Verification

Run the following command on both routers:

```cisco
show ipv6 route
```

Displays connected IPv6 networks and configured static routes.

### 6. End-to-End IPv6 Connectivity (Ping)

- **PC0** is designed to obtain an IPv6 address from the `2001:db8:acad:1::/64` network through SLAAC and receive additional configuration through Stateless DHCPv6.
- **PC1** is designed to obtain an IPv6 address from the `2001:db8:acad:3:aaaa::/80` DHCPv6 pool through the Stateful DHCPv6 Relay process.
- IPv6 ping tests between PC0 and PC1 are intended to verify end-to-end connectivity across both LANs.

**Testing Status:**

- IPv6 connectivity between R1 and R2 was successfully verified using ICMPv6 ping.
- The Stateless DHCPv6 pool was configured on R1.
- The Stateful DHCPv6 pool was configured on R1.
- The M-flag was verified on R2's LAN interface.
- The DHCPv6 Relay command was rejected by the simulated IOS environment.
- No DHCPv6 client bindings were observed on R1 during testing.
- Successful DHCPv6 address assignment to PC1 through the relay and end-to-end connectivity between PC0 and PC1 remain unverified.

---

## Known Limitations – Cisco Packet Tracer

During the implementation and testing of this project, a limitation was encountered with the DHCPv6 Relay Agent functionality in the Cisco Packet Tracer simulation environment.

The following command was rejected by the simulated IOS on the Cisco ISR 4331 router (R2):

```cisco
ipv6 dhcp relay destination 2001:DB8:ACAD:2::1 g0/0/0
```

The router returned an `Invalid input detected` error. The same error occurred when attempting the command without specifying the outgoing interface.

Additional troubleshooting confirmed that:

- The DHCPv6 Stateful pool was configured on R1.
- The IPv6 connection between R1 and R2 was successfully established.
- R2's LAN interface had the Managed Configuration flag (M-flag) enabled.
- R1 showed no DHCPv6 client bindings during testing.

As a result, the DHCPv6 Relay functionality could not be fully configured or verified in this Packet Tracer environment.

**Important:** The Relay Agent configuration is documented as the intended design of this lab, not as a successfully tested implementation.

Further validation using a network emulation platform with appropriate DHCPv6 Relay support, such as GNS3 or EVE-NG, is recommended.

---

## Key Takeaways

Through this project, I gained practical experience with:

- Configuring Stateless and Stateful DHCPv6 services on Cisco IOS routers.
- Understanding the differences between SLAAC, Stateless DHCPv6, and Stateful DHCPv6.
- Controlling client autoconfiguration behavior using ICMPv6 Neighbor Discovery flags (`O-flag` and `M-flag`).
- Understanding the role of DHCPv6 Relay Agents in forwarding DHCPv6 messages across routed networks.
- Configuring IPv6 static default routes for communication between remote networks.
- Verifying DHCPv6 pools, IPv6 routing tables, and interface settings.
- Identifying and troubleshooting simulation limitations when implementing IPv6 services in Cisco Packet Tracer.

## Screenshots

### 1. Network Topology

Shows the dual-router IPv6 topology connecting `LAN 1` (Stateless DHCPv6) and `LAN 2` (intended Stateful DHCPv6 via Relay Agent).

![Network Topology](screenshots/topology.png)

### 2. DHCPv6 Verification & Connectivity Tests

Demonstrates the available verification results, including:

- `show ipv6 dhcp pool` on R1.
- O-flag verification on R1 using `show ipv6 interface g0/0/1`.
- M-flag verification on R2 using `show ipv6 interface g0/0/1`.
- `show ipv6 route` to verify IPv6 routing information.
- Successful R1-to-R2 connectivity test using IPv6 ping.

![DHCPv6 Verification](screenshots/verification.png)

**Note:** The screenshots document the configurations and tests actually performed. They do not represent successful end-to-end DHCPv6 Relay operation.

---

## Project Files

- `IPv6-DHCPv6-Relay.pkt` — Cisco Packet Tracer topology file.
- `screenshots/` — Network topology (`topology.png`) and CLI verification (`verification.png`) screenshots.
- `README.md` — Router configurations, technical explanations, verification results, and documented simulation limitations.

**Project 08/30 – 30 Projects in 30 Days**

*Learn. Practice. Build.*