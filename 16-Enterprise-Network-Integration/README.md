# DAY 16 — Enterprise Network Integration

## Project Overview

This project is based on the Cisco CCNA 2 SRWE Practice Final Assessment (Part 2).

It demonstrates the integration of multiple networking technologies in an enterprise network environment for XYZ Corporation, connecting headquarters, branch, office, and cloud networks.

The assessment focuses on switch security, IPv4 and IPv6 addressing, DHCP services, static routing, floating static routes, and centralized wireless network management using a Wireless LAN Controller (WLC).

## Network Topology

The network represents a multi-site enterprise infrastructure consisting of:

- Headquarters Network
- Branch Network
- Office Network
- Cloud Network
- Wireless Network
- Centralized RADIUS Authentication Server

## Technologies Implemented

### 1. Switch Security
- Port Security
- Sticky MAC Address Learning
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- BPDU Guard
- Spanning Tree PortFast
- Unused Port Security

### 2. Addressing and DHCP
- IPv4 Addressing
- IPv6 Addressing
- Router-on-a-Stick
- DHCP Pool Configuration
- DHCP Excluded Addresses
- DHCP Client Configuration

### 3. Static Routing
- IPv4 Static Routes
- IPv6 Static Routes
- Default Routes
- Floating Static Routes
- Administrative Distance
- Primary and Backup Paths

### 4. Wireless LAN Configuration
- Wireless LAN Controller (WLC)
- WLAN Interface Configuration
- WPA2-Enterprise
- AES Encryption
- 802.1X Authentication
- RADIUS Server Integration
- FlexConnect Local Switching
- FlexConnect Local Authentication

### 5. Network Management
- DHCP Scope Configuration
- SNMP Management Configuration (assessment requirement)

## Configuration Summary

The enterprise network was configured to provide connectivity between multiple network segments while implementing security and redundancy mechanisms.

IPv4 and IPv6 static routing were configured to establish communication between remote networks. Floating static routes were added to provide backup paths in case of primary route failure.

Wireless services were configured through a centralized WLC using WPA2-Enterprise authentication and RADIUS integration.

## Verification and Testing

The following commands were used to verify network configurations:

```cisco
show port-security
show port-security address
show ip dhcp snooping
show ip arp inspection
show ip route
show ipv6 route
show ip dhcp binding
```

## Screenshots

### 1. Network Topology

![Network Topology](screenshots/01-Network-Topology.png)

### 2. Port Security

![Port Security](screenshots/02-Port-Security.png)

### 3. DHCP Snooping

![DHCP Snooping](screenshots/03-DHCP-Snooping.png)

### 4. Dynamic ARP Inspection

![Dynamic ARP Inspection](screenshots/04-Dynamic-ARP-Inspection.png)

### 5. IPv4 Static Routing

![IPv4 Routing](screenshots/05-Branch-IPv4-Routing.png)

### 6. IPv6 Static Routing

![IPv6 Routing](screenshots/06-Branch-IPv6-Routing.png)

## Assessment Notes

This project was completed as a practical simulation of the Cisco CCNA 2 SRWE Final Assessment.

Since the assessment environment does not allow saving the Packet Tracer project file, screenshots are used to document the implemented configurations and verification results.

The SNMP configuration and final wireless client connectivity were not fully verified during this assessment session.

---

**Challenge:** 30 Projects in 30 Days  
**Day:** 16/30  
**Platform:** Cisco Packet Tracer  
**Track:** CCNA 2 — Switching, Routing, and Wireless Essentialsلأ