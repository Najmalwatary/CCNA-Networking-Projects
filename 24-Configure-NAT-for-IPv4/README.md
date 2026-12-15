# 24 - Configure NAT for IPv4

## Project Overview

This project demonstrates how to configure and verify Network Address Translation (NAT) on a Cisco router using Cisco Packet Tracer.

The network uses a single router (R2) to provide NAT services for three internal LANs. It implements Dynamic NAT with Port Address Translation (PAT) for internal clients and Static NAT to make an internal web server accessible from the outside network.

## Objectives

- Configure Dynamic NAT with PAT.
- Configure Static NAT.
- Create and apply a named standard access control list.
- Configure NAT inside and outside interfaces.
- Verify NAT translations and statistics.
- Test connectivity between internal and external networks.

## Network Topology

The topology consists of:

- **R1:** Connects the first internal LAN.
- **R2:** Central router responsible for NAT configuration.
- **R3:** Connects the third internal LAN.
- **PC1:** Internal client in LAN 1.
- **PC2:** Internal client in LAN 3.
- **local.pka:** Internal web server in LAN 2.
- **Outside PC:** External client used to test Static NAT.
- **cisco.pka:** External web server used to test outbound connectivity.

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | S0/0/0 | 10.1.1.1/30 |
| R1 | F0/0 | 192.168.10.1/24 |
| R2 | S0/0/0 | 10.1.1.2/30 |
| R2 | S0/0/1 | 10.2.2.1/30 |
| R2 | S0/1/0 | 209.165.200.225/27 |
| R2 | F0/0 | 192.168.20.1/24 |
| R3 | S0/0/1 | 10.2.2.2/30 |
| R3 | F0/0 | 192.168.30.1/24 |
| PC1 | NIC | 192.168.10.10/24 |
| PC2 | NIC | 192.168.30.10/24 |
| local.pka | NIC | 192.168.20.254/24 |
| Outside PC | NIC | 209.165.201.14/28 |
| cisco.pka | NIC | 209.165.201.30/28 |

## NAT Configuration

All NAT configurations were performed on R2.

### 1. Named Standard ACL

Created a named standard ACL to identify the three internal networks:

```cisco
ip access-list standard R2NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
```

### 2. Dynamic NAT with PAT

Created a NAT pool using the first usable address from the `209.165.202.128/30` network:

```cisco
ip nat pool R2POOL 209.165.202.129 209.165.202.129 netmask 255.255.255.252

ip nat inside source list R2NAT pool R2POOL overload
```

The `overload` keyword enables multiple internal hosts to share the same public IP address by using different port numbers.

### 3. Static NAT

Mapped the internal web server to the second usable address:

```cisco
ip nat inside source static 192.168.20.254 209.165.202.130
```

This allows external clients to access the internal server using its public IP address.

### 4. NAT Interface Configuration

```cisco
interface Serial0/0/0
 ip nat inside

interface Serial0/0/1
 ip nat inside

interface FastEthernet0/0
 ip nat inside

interface Serial0/1/0
 ip nat outside
```

## Verification Commands

The following commands were used to verify the NAT configuration:

```cisco
show ip nat translations
show ip nat statistics
show access-lists R2NAT
```

## Test Results

- All internal PCs successfully pinged the external server.
- Internal clients accessed the external web server.
- Dynamic NAT with PAT successfully translated internal addresses using `209.165.202.129`.
- Static NAT successfully mapped `192.168.20.254` to `209.165.202.130`.
- The Outside PC successfully accessed the internal web server through its public IP address.
- NAT translations and statistics confirmed that both NAT methods were working correctly.

### NAT Statistics

| Metric | Result |
|---|---:|
| Total Translations | 9 |
| Static Translations | 1 |
| Dynamic Translations | 8 |
| Hits | 15 |
| Misses | 9 |

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. NAT Configuration
![NAT Configuration](screenshots/02-nat-configuration.png)

### 3. NAT Translations
![NAT Translations](screenshots/03-nat-translations.png)

### 4. NAT Statistics
![NAT Statistics](screenshots/04-nat-statistics.png)

## Conclusion

This project demonstrates how Dynamic NAT with PAT and Static NAT can work together on a Cisco router.

Dynamic NAT with PAT allows multiple internal devices to share a single public IP address, while Static NAT provides a permanent public mapping for an internal web server.

Both configurations were successfully implemented and verified in Cisco Packet Tracer.

---

**Project 24/30 — Cisco Networking Projects Challenge**