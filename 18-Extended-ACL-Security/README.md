# DAY 18 — Extended ACL Security

## Project Overview

This project demonstrates how to implement Extended Access Control Lists (ACLs) to control network traffic based on source IP addresses, destination IP addresses, and traffic types.

The network uses two Extended ACLs to apply different access policies to two separate LANs. PC1 is allowed to access the server using FTP and ICMP, while PC2 is allowed to access it using HTTP and ICMP.

The project demonstrates both numbered and named Extended ACLs, including their application to router interfaces in the inbound direction.

## Technologies Used

- Numbered Extended ACL (ACL 100)
- Named Extended ACL (HTTP_ONLY)
- Inbound ACL Application
- TCP and ICMP Traffic Filtering
- Implicit Deny

## Network Topology

The network consists of:

- 1 Cisco Router (R1)
- 1 Server
- 2 PCs (PC1 and PC2)

The router connects two separate client LANs and a server network.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 172.22.34.65 | 255.255.255.224 | N/A |
| R1 | G0/1 | 172.22.34.97 | 255.255.255.240 | N/A |
| R1 | G0/2 | 172.22.34.1 | 255.255.255.192 | N/A |
| PC1 | NIC | 172.22.34.66 | 255.255.255.224 | 172.22.34.65 |
| PC2 | NIC | 172.22.34.98 | 255.255.255.240 | 172.22.34.97 |
| Server | NIC | 172.22.34.62 | 255.255.255.192 | 172.22.34.1 |

## ACL Configuration

### 1. Numbered Extended ACL — ACL 100

This ACL controls traffic entering R1 through interface G0/0 from PC1's LAN.

**Access Policy:**
- Permit FTP traffic from PC1's LAN to the server.
- Permit ICMP traffic from PC1's LAN to the server.
- Deny all other traffic by the implicit deny rule.

```cisco
access-list 100 permit tcp 172.22.34.64 0.0.0.31 host 172.22.34.62 eq ftp
access-list 100 permit icmp 172.22.34.64 0.0.0.31 host 172.22.34.62

interface gigabitEthernet 0/0
ip access-group 100 in
```

### 2. Named Extended ACL — HTTP_ONLY

This ACL controls traffic entering R1 through interface G0/1 from PC2's LAN.

**Access Policy:**
- Permit HTTP traffic from PC2's LAN to the server.
- Permit ICMP traffic from PC2's LAN to the server.
- Deny all other traffic by the implicit deny rule.

```cisco
ip access-list extended HTTP_ONLY
permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www
permit icmp 172.22.34.96 0.0.0.15 host 172.22.34.62

interface gigabitEthernet 0/1
ip access-group HTTP_ONLY in
```

## Verification and Testing

The network was tested from both client PCs to verify that the configured access policies work correctly.

### PC1 Testing

| Test | Expected Result | Actual Result |
|---|---|---|
| Ping Server | Allowed | Successful |
| FTP to Server | Allowed | Successful |
| Ping PC2 | Blocked | Blocked |

PC1 successfully established an FTP connection to the server using the configured credentials. Communication with PC2 was blocked.

### PC2 Testing

| Test | Expected Result | Actual Result |
|---|---|---|
| Ping Server | Allowed | Successful |
| HTTP to Server | Allowed | Successful |
| FTP to Server | Blocked | Blocked |

PC2 successfully accessed the server's web page, while FTP access was blocked as intended.

## Key Learning Outcomes

- Understanding the difference between numbered and named Extended ACLs.
- Filtering traffic using source and destination IP addresses.
- Controlling TCP traffic based on destination port numbers.
- Applying ACLs inbound on router interfaces.
- Understanding the implicit deny rule.
- Verifying ACL behavior through practical connectivity tests.

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. Extended ACL Configuration
![Extended ACL Configuration](screenshots/02-acl-configuration.png)

### 3. ACL Application on Router Interfaces
![ACL Interface Application](screenshots/03-acl-interface-application.png)

### 4. PC1 Verification
![PC1 Verification](screenshots/04-pc1-verification.png)

### 5. PC2 Verification
![PC2 Verification](screenshots/05-pc2-verification.png)

### 6. HTTP Access Verification
![HTTP Access Verification](screenshots/06-http-access.png)

## Conclusion

This project demonstrates how Extended ACLs can enforce different access policies for separate network segments. By using both numbered and named ACLs, the network allows only the required services while blocking unauthorized traffic.

All configured access policies were successfully verified in Cisco Packet Tracer.