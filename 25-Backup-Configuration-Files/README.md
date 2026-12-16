# Day 25 — Back Up Configuration Files

## Project Overview

This project demonstrates how to restore router configurations from a TFTP server and create new backups of both router configuration files and Cisco IOS images using Cisco Packet Tracer.

The scenario simulates a real-world network recovery situation where a failed router is replaced with a new device, and its previous configuration must be restored from a TFTP server to bring the network back online.

## Objectives

- Establish connectivity between the router and the TFTP server.
- Restore the router configuration from a TFTP server.
- Verify the restored configuration and interface status.
- Back up the running configuration to the TFTP server.
- Back up the Cisco IOS image to the TFTP server.

## Technologies and Commands

- TFTP (Trivial File Transfer Protocol)
- Cisco IOS Configuration Management
- Configuration Backup and Recovery
- IOS Image Backup
- Network Connectivity Testing

### Important Commands

| Command | Purpose |
|---|---|
| `copy tftp running-config` | Restore configuration from TFTP |
| `show running-config` | Display the current configuration |
| `show ip interface brief` | Verify interface status |
| `copy running-config tftp:` | Back up router configuration |
| `show flash:` | Display files stored in Flash |
| `copy flash tftp:` | Back up IOS image to TFTP |
| `copy running-config startup-config` | Save configuration to NVRAM |

## Implementation

### Part 1: Establish Connectivity to TFTP Server

Configured and activated the router's GigabitEthernet 0/0 interface and verified connectivity to the TFTP server using ICMP.

### Part 2: Restore Configuration from TFTP Server

Restored the saved configuration file `RTA-confg` from the TFTP server using:

```cisco
copy tftp running-config
```

Verified the restored configuration and interface status, then addressed any interface issues.

### Part 3: Back Up Configuration and IOS

Changed the router hostname to `RTA-1` and saved the configuration to NVRAM.

Backed up the running configuration:

```cisco
copy running-config tftp:
```

Then backed up the Cisco IOS image:

```cisco
copy flash tftp:
```

Both files were successfully transferred to the TFTP server.

## Screenshots

### 1. Network Topology

![Network Topology](screenshots/01-network-topology.png)

### 2. TFTP Connectivity

![TFTP Connectivity](screenshots/02-tftp-connectivity.png)

### 3. Configuration Restore and Verification

![Configuration Restore and Verification](screenshots/03-configuration-restore.png)

### 4. Configuration and IOS Backup

![Configuration and IOS Backup](screenshots/04-tftp-backup-files.png)

## Verification Results

- Successfully established connectivity with the TFTP server.
- Successfully restored the router configuration.
- Verified the router configuration and interface status.
- Successfully backed up the router configuration.
- Successfully transferred the Cisco IOS image to the TFTP server.

## Conclusion

This project demonstrates the importance of configuration management and backup strategies in network administration. It highlights how TFTP can be used to restore network devices and preserve essential configuration files and IOS images for recovery purposes.

---

**Project:** Day 25/30  
**Platform:** Cisco Packet Tracer  
**Topic:** Network Configuration Backup and Recovery