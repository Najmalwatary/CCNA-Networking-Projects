# DAY 22/30 — Configure Dynamic NAT

## Project Overview

This project demonstrates how to configure Dynamic Network Address Translation (Dynamic NAT) in Cisco Packet Tracer.

The objective is to allow internal devices to access an external web server by dynamically assigning public IP addresses from a NAT pool.

Unlike Static NAT, Dynamic NAT does not use a permanent one-to-one mapping. It assigns an available public IP address from the configured pool when an internal device initiates communication.

## Technologies Used

- Dynamic NAT
- Standard Access Control List (ACL)
- NAT Pool
- IPv4 Addressing

## Network Topology

The network consists of:

- R1: Connects the internal LANs.
- R2: Performs Dynamic NAT.
- S1 and S2: Provide LAN connectivity.
- PC1 and PC2: Connected to the 172.16.10.0/24 network.
- L1: Connected to the 172.16.11.0/24 network.
- Server1: External web server.

## Network Configuration

| Device | Interface | IP Address | Description |
|---|---|---|---|
| R1 | G0/0 | 172.16.10.254 | LAN 1 Gateway |
| R1 | G0/1 | 172.16.11.254 | LAN 2 Gateway |
| R1 | S0/0/1 | 172.16.1.2 | Link to R2 |
| R2 | S0/0/1 | 172.16.1.1 | NAT Inside |
| R2 | S0/0/0 | 209.165.200.225 | NAT Outside |
| Server1 | — | 209.165.201.5 | External Web Server |

## Dynamic NAT Configuration

The following configuration was applied on R2.

### 1. Configure Standard ACL

```cisco
access-list 1 permit 172.16.0.0 0.0.255.255
```

### 2. Configure NAT Pool

The pool contains two public IP addresses:

```cisco
ip nat pool DYNAMIC-POOL 209.165.200.229 209.165.200.230 netmask 255.255.255.252
```

### 3. Associate ACL with NAT Pool

```cisco
ip nat inside source list 1 pool DYNAMIC-POOL
```

### 4. Configure NAT Interfaces

```cisco
interface serial 0/0/1
 ip nat inside
exit

interface serial 0/0/0
 ip nat outside
exit
```

## Verification

The following commands were used to verify the configuration:

```cisco
show running-config | include nat
show access-lists
show ip nat translations
show ip nat statistics
show ip interface brief
```

The NAT statistics confirmed that both public addresses were allocated:

```text
Total translations: 5 (0 static, 5 dynamic, 5 extended)

allocated 2 (100%)
misses 88
```

## Connectivity Testing

The external web server was accessed using its IP address:

`209.165.201.5`

Test results:

| Device | Result |
|---|---|
| PC1 | Successful |
| PC2 | Successful |
| L1 | Request Timeout |

PC1 and PC2 successfully accessed the web server using the two available public IP addresses.

L1 could not establish a translation because both addresses in the NAT pool were already allocated.

## Key Takeaways

- Dynamic NAT assigns public IP addresses from a configured pool.
- Standard ACLs identify which internal addresses are eligible for translation.
- NAT Inside and NAT Outside must be configured on the appropriate interfaces.
- The available NAT pool size limits the number of simultaneous address allocations.
- NAT statistics help identify pool utilization and translation misses.

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. Dynamic NAT Configuration
![Dynamic NAT Configuration](screenshots/02-dynamic-nat-configuration.png)

### 3. NAT Translations and Statistics
![NAT Translations and Statistics](screenshots/03-nat-translations.png)

### 4. Connectivity Testing
![Connectivity Testing](screenshots/04-connectivity-testing.png)


---

**Challenge Progress: 22/30 Projects Completed**

**Tool:** Cisco Packet Tracer  
**Topic:** CCNA 2 — Switching, Routing, and Wireless Essentials (SRWE)