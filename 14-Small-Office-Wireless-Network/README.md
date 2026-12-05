# DAY 14 — Small Office Wireless Network

## Project Overview

This project demonstrates the configuration of a small office wireless network using Cisco Packet Tracer.

The network provides wired and wireless connectivity, secure wireless access, automatic IP address assignment, and extended wireless coverage through an additional Access Point.

The project also includes WAN configuration, router administration, and DHCP network modification.

## Technologies & Concepts

- **Wireless LAN Configuration:** Configuring SSID, wireless channels, and connecting wireless clients.
- **WPA2 Wireless Security:** Implementing WPA2-Personal authentication with AES encryption.
- **DHCP Configuration:** Automatically assigning IP addresses and modifying the DHCP address pool.

### Additional Concepts

- Access Point deployment and wireless coverage extension.
- WAN static IP configuration.
- DNS configuration.
- Wireless router administration and password management.
- DHCP lease renewal using `ipconfig /renew`.

## Network Topology

The network consists of:

| Device | Quantity |
|---|---:|
| Wireless Router (WR) | 1 |
| Access Point (AP) | 1 |
| Admin PC | 1 |
| Laptops | 3 |
| Internet Cloud | 1 |
| Web Server | 1 |

## Network Configuration

### 1. Wireless Router Configuration

- Configured the wireless router's LAN and WAN settings.
- Assigned a static WAN IP address.
- Configured the SSID as `aCompany`.
- Selected Channel 6 for the 2.4 GHz network.
- Disabled both 5 GHz frequencies.

### 2. Wireless Security

- Configured WPA2-Personal security.
- Selected AES encryption.
- Set a wireless passphrase.
- Connected wireless clients securely to the network.

### 3. Access Point Configuration

- Connected an additional Access Point to the wireless router.
- Configured the AP with the same SSID and security settings.
- Extended wireless coverage to another area.
- Connected an additional laptop through the AP.

### 4. DHCP and Network Administration

- Verified automatic IP address assignment.
- Changed the LAN network from `192.168.0.0/24` to `192.168.50.0/24`.
- Configured the DHCP address pool to provide 50 available IP addresses starting from `192.168.50.100`.
- Updated DNS settings.
- Renewed client IP addresses after changing the network configuration.
- Changed the wireless router's administrative password.

## WAN Configuration

The wireless router's Internet interface was configured with the following static settings:

| Parameter | Value |
|---|---|
| IP Address | 209.165.200.225 |
| Subnet Mask | 255.255.255.252 |
| Default Gateway | 209.165.200.226 |
| DNS Server | 209.165.201.1 |

## Verification & Testing

The following tests were performed:

- Verified wired connectivity between the Admin PC and wireless router.
- Successfully connected wireless clients to the configured SSID.
- Verified WPA2 wireless authentication.
- Confirmed wireless connectivity through the additional Access Point.
- Verified DHCP address assignment and renewal.
- Tested access to the external web server at `www.cisco.pka`.

## Screenshots

### 1. Network Topology

The complete network topology showing the wireless router, connected devices, additional Access Point, Internet Cloud, and web server.

![Network Topology](screenshots/01-network-topology.png)

### 2. Wireless Configuration & Security

The wireless network configuration showing the SSID, channel selection, WPA2 security mode, and AES encryption.

![Wireless Configuration](screenshots/02-wireless-configuration.png)

### 3. DHCP Network Configuration

The updated LAN IP address and DHCP configuration after changing the network to `192.168.50.0/24`.

![DHCP Configuration](screenshots/03-dhcp-configuration.png)

## Conclusion

This project demonstrates the practical implementation of a small office wireless network, including wireless connectivity, WPA2 security, DHCP configuration, and extended wireless coverage through an additional Access Point.

**Tools Used:** Cisco Packet Tracer

**Challenge:** 30 Projects in 30 Days — Day 14/30