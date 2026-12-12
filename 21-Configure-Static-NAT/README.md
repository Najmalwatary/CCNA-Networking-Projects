# DAY 21/30 — Configure Static NAT

## Project Overview

This project demonstrates how to configure Static Network Address Translation (Static NAT) in Cisco Packet Tracer.

The goal is to allow external devices to access an internal web server using a public IP address instead of its private IP address.

Static NAT creates a permanent one-to-one mapping between the server's private IP address and its public IP address.

## Technologies Used

- Static NAT
- IPv4 Addressing
- NAT Inside and Outside Interfaces

## Network Configuration

| Device | Interface | IP Address | Description |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | 172.16.16.14/28 | NAT Inside |
| R1 | Serial0/0/0 | 209.165.201.2/29 | NAT Outside |
| Server1 | — | 172.16.16.1 | Inside Local Address |
| Server1 | — | 64.100.50.1 | Inside Global Address |

## Static NAT Configuration

The following commands were configured on R1:

```cisco
! Configure Static NAT
ip nat inside source static 172.16.16.1 64.100.50.1

! Configure Inside Interface
interface GigabitEthernet0/0
 ip nat inside

! Configure Outside Interface
interface Serial0/0/0
 ip nat outside
```

## Verification

The following commands were used to verify the configuration:

```cisco
show running-config
show ip nat translations
show ip nat statistics
show ip interface brief
```

The NAT translation table confirmed the static mapping:

| Inside Global | Inside Local |
|---|---|
| 64.100.50.1 | 172.16.16.1 |

## Connectivity Testing

The project included connectivity tests before and after configuring Static NAT.

**Before NAT:**
- External devices could not access the server using its private IP address.
- PC1 successfully pinged R1's public-facing interface.

**After NAT:**
- PC1 successfully accessed the server using `64.100.50.1`.
- L1 successfully accessed the server using its public IP address.
- The server's web page displayed:

`Welcome to Server1!`

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. Static NAT Configuration
![Static NAT Configuration](screenshots/02-static-nat-configuration.png)

### 3. NAT Translations and Statistics
![NAT Translations and Statistics](screenshots/03-nat-translations.png)

### 4. Successful Server Access
![Successful Server Access](screenshots/04-server-access.png)

## Key Takeaways

- Static NAT provides a permanent one-to-one mapping between private and public IP addresses.
- NAT Inside and NAT Outside must be configured on the correct router interfaces.
- Static NAT allows external devices to access internal servers through public IP addresses.
- NAT translation and statistics commands help verify the configuration.

---

**Challenge Progress: 21/30 Projects Completed**

**Tool:** Cisco Packet Tracer  
**Topic:** CCNA 2 — Switching, Routing, and Wireless Essentials (SRWE)
