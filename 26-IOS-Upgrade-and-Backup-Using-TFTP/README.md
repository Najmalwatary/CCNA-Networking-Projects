# Day 26 – IOS Upgrade and Backup Using TFTP

## Project Overview

This project demonstrates how to use a TFTP (Trivial File Transfer Protocol) server to manage Cisco IOS images in a network environment.

The lab focuses on upgrading the IOS software on a Cisco router and switch, as well as backing up an existing IOS image from another router to a TFTP server.

## Objectives

- Upgrade the IOS image on Router R2 using a TFTP server.
- Upgrade the IOS image on Switch S1 using a TFTP server.
- Back up the existing IOS image from Router R1 to the TFTP server.
- Verify the installed IOS versions after the upgrades.

## Network Topology

The network consists of:

- **R1:** Cisco ISR 4300 Router
- **R2:** Cisco 1941 Router
- **S1:** Cisco Catalyst 2960 Switch
- **TFTP Server:** Centralized server for transferring and storing IOS images.

![Network Topology](screenshots/01-network-topology.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0/0 | 192.168.2.1 | 255.255.255.0 |
| R2 | G0/0 | 192.168.2.2 | 255.255.255.0 |
| S1 | VLAN 1 | 192.168.2.3 | 255.255.255.0 |
| TFTP Server | FastEthernet | 192.168.2.254 | 255.255.255.0 |

**Default Gateway:** 192.168.2.1

## IOS Images

| Device | IOS Image |
|---|---|
| R2 | `c1900-universalk9-mz.SPA.155-3.M4a.bin` |
| S1 | `c2960-lanbasek9-mz.150-2.SE4.bin` |
| R1 | `isr4300-universalk9.03.16.05.S.155-3.S5-ext.SPA.bin` |

## Implementation

### 1. TFTP Server Configuration

The TFTP service was enabled on the server, and the required IOS image files were made available for transferring and backup operations.

![TFTP Server Configuration](screenshots/02-tftp-server-configuration.png)

### 2. Router R2 IOS Upgrade

The new IOS image was transferred from the TFTP server to R2's flash memory.

The router was configured to boot using the new IOS image.

![R2 IOS Transfer](screenshots/03-r2-ios-transfer.png)

### 3. Router R2 Verification

The `show version` command was used to verify that R2 successfully booted with the upgraded IOS image.

**Verified IOS Version:** `15.5(3)M4a`

![R2 IOS Verification](screenshots/04-r2-ios-verification.png)

### 4. Switch S1 IOS Upgrade and Verification

The new IOS image was transferred to S1, and the switch was configured to use the new image.

The `show version` command confirmed the installed IOS version.

**Verified IOS Version:** `15.0(2)SE4`

![S1 IOS Verification](screenshots/05-s1-ios-verification.png)

### 5. Router R1 IOS Backup

The existing IOS image on R1 was copied from flash memory to the TFTP server.

The TFTP server file list was used to verify that the backup image was stored successfully.

## Verification Results

| Task | Result |
|---|---|
| TFTP Server Configuration | Successful |
| R2 IOS Upgrade | Successful |
| R2 IOS Version Verification | Successful |
| S1 IOS Upgrade | Successful |
| S1 IOS Version Verification | Successful |
| R1 IOS Backup to TFTP | Successful |

## Conclusion

This lab demonstrated how TFTP can be used to transfer Cisco IOS images, upgrade network devices, and back up existing IOS software.

These operations are important for network maintenance, software management, and disaster recovery.

---

**Challenge:** 30 Days of Networking Projects  
**Day:** 26/30  
**Platform:** Cisco Packet Tracer