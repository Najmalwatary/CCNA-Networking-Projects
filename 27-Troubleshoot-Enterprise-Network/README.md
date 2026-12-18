# Day 27 – Troubleshoot Enterprise Networks

## Project Overview

This project focuses on troubleshooting an enterprise network using Cisco Packet Tracer. The activity involves identifying, analyzing, and resolving configuration issues across multiple network devices to restore full network connectivity.

The network includes multiple routers, switches, PCs, and external servers. Several intentional misconfigurations were introduced, requiring systematic troubleshooting across Switching, DHCP, Routing, NAT, and WAN technologies.

## Objectives

- Identify and resolve network configuration issues.
- Restore proper VLAN and EtherChannel operation.
- Verify trunking and Spanning Tree configurations.
- Correct DHCP configuration and IP addressing issues.
- Troubleshoot OSPFv2 and OSPFv3 routing.
- Verify default route propagation.
- Correct NAT interface configuration.
- Restore proper WAN path selection and backup connectivity.
- Verify end-to-end IPv4 and IPv6 connectivity.

## Technologies & Concepts

| Category | Technologies |
|---|---|
| Switching | VLANs, Port Security |
| EtherChannel | Static EtherChannel (Mode ON) |
| Trunking | IEEE 802.1Q, Native VLAN |
| Spanning Tree | PVST+ |
| DHCP | DHCP Server, DHCP Pools |
| Routing | OSPFv2, OSPFv3 |
| NAT | NAT Configuration |
| WAN | Fiber Links, Serial Backup |
| Troubleshooting | Ping, Traceroute, Show Commands |

## Network Topology

![Network Topology](screenshots/Topology.png)

## Troubleshooting & Implementation

### 1. Switching Technologies
- Verified Port Security configuration on S1.
- Corrected VLAN assignments.
- Restored EtherChannel operation on S3.
- Verified trunk configurations and native VLAN settings.
- Configured S2 as the Root Bridge for all VLANs using PVST+.

### 2. DHCP Configuration
- Inspected DHCP pools on R3.
- Corrected default gateway settings for LAN40 and LAN50.
- Renewed IP addresses on client devices.
- Verified DHCP address assignments.

### 3. Routing Configuration
- Verified OSPF Process ID 1.
- Corrected IPv4 default route propagation.
- Corrected IPv6 default route propagation through OSPFv3.
- Verified routing tables and network reachability.
- Configured passive interfaces on R3.

### 4. NAT Configuration
- Inspected NAT translations and statistics.
- Identified the missing NAT inside configuration on the serial interface.
- Corrected the NAT interface configuration.
- Verified external connectivity.

### 5. WAN Technologies
- Investigated incorrect routing path selection.
- Corrected OSPF interface cost settings.
- Verified traffic forwarding through the preferred fiber link.
- Tested the serial backup link by simulating a fiber link failure.

## Verification & Testing

The following tests were performed:

- EtherChannel status verification.
- VLAN and trunk verification.
- Spanning Tree root bridge verification.
- DHCP address and gateway verification.
- IPv4 and IPv6 routing verification.
- OSPF and OSPFv3 neighbor verification.
- NAT translations and statistics verification.
- Traceroute path verification.
- Backup WAN connectivity testing.
- End-to-end network connectivity testing.

## Screenshots

### Switching Verification
![Switching Verification](screenshots/Switching-Verification.png)

### DHCP Verification
![DHCP Verification](screenshots/DHCP-Verification.png)

### Routing Verification
![Routing Verification](screenshots/Routing-Verification.png)

### WAN Verification
![WAN Verification](screenshots/WAN-Verification.png)

### Final Assessment
![Final Assessment](screenshots/Final-Assessment.png)

## Project Files

- `27-Troubleshoot-Enterprise-Network.pka` – Cisco Packet Tracer activity file.
- `screenshots/` – Project screenshots and verification evidence.

## Final Result

**Successfully completed!**

The enterprise network troubleshooting activity was successfully completed, with all assessment requirements satisfied.

This project strengthened practical skills in network troubleshooting, configuration analysis, routing, switching, and enterprise network connectivity.

---

**Challenge:** 30 Projects in 30 Days  
**Day:** 27/30  
**Platform:** Cisco Packet Tracer  
**Focus:** CCNA 2 – Switching, Routing, and Troubleshooting