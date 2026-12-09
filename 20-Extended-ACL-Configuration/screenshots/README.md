# Day 20 — Configure and Verify Extended ACLs

## Project Overview

This project demonstrates the configuration and verification of Extended Access Control Lists (ACLs) in a small enterprise network using Cisco Packet Tracer.

The network represents a company with separate departments, including Operations, Sales, and Management. Extended ACLs are implemented to enforce security policies between these departments while allowing authorized traffic.

## Technologies Implemented

- VLANs — Department segmentation.
- 802.1Q Trunking — VLAN communication between switches and router.
- Inter-VLAN Routing — Communication between different VLANs.
- SSH — Secure remote device management.
- Extended Named ACLs — Traffic filtering based on source, destination, and protocol.

## Network Topology

The network consists of:

- 2 Routers (R1, R2)
- 2 Layer 2 Switches (S1, S2)
- 2 PCs (PC-A, PC-B)
- 1 Server (Server-A)

### VLAN and IP Addressing

| VLAN | Department | Network | Gateway |
|---|---|---|---|
| 20 | Management | 10.20.0.0/24 | 10.20.0.1 |
| 30 | Operations | 10.30.0.0/24 | 10.30.0.1 |
| 40 | Sales | 10.40.0.0/24 | 10.40.0.1 |
| — | Server Network | 172.16.1.0/24 | 172.16.1.1 |

## Security Policies

Two Named Extended ACLs were configured on R1.

### 1. SALES-IN

Applied inbound on `GigabitEthernet0/0/1.40`.

Policies:

- Block SSH traffic from Sales to the Management network.
- Block HTTP and HTTPS access from Sales to Server-A.
- Block ICMP Echo requests from Sales to Operations.
- Block ICMP Echo requests from Sales to Management.
- Permit all other IP traffic from Sales.

### 2. OPERATIONS-IN

Applied inbound on `GigabitEthernet0/0/1.30`.

Policies:

- Block ICMP Echo requests from Operations to Sales.
- Permit all other IP traffic from Operations.

## Verification and Testing

All baseline connectivity tests were successful before applying ACLs.

After implementing the security policies, the following results were verified:

| Source | Destination / Service | Expected Result | Actual Result |
|---|---|---|---|
| PC-A (Operations) | PC-B (Sales) — ICMP | Blocked | Blocked |
| PC-A (Operations) | Management Gateway | Allowed | Allowed |
| PC-B (Sales) | PC-A (Operations) — ICMP | Blocked | Blocked |
| PC-B (Sales) | Management Gateway — ICMP | Blocked | Blocked |
| PC-B (Sales) | R1 — ICMP | Allowed | Allowed |
| PC-B (Sales) | Server-A — HTTPS | Blocked | Blocked |
| PC-A (Operations) | Server-A — HTTPS | Allowed | Allowed |
| PC-B (Sales) | R2 — SSH | Blocked | Blocked |
| PC-B (Sales) | R1 — SSH | Allowed | Allowed |

## ACL Verification

The command below was used to verify the configured ACLs and their match counters:

```cisco
show ip access-lists
```

The router successfully recorded matching traffic against the configured permit and deny rules, confirming that the security policies were enforced.

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. VLAN and Trunk Configuration
![VLAN and Trunk Configuration](screenshots/02-vlan-trunk-configuration.png)

### 3. Extended ACL Configuration
![Extended ACL Configuration](screenshots/03-extended-acl-configuration.png)

### 4. ACL Verification and Match Counters
![ACL Verification](screenshots/04-acl-verification.png)

### 5. SSH Security Tests
![SSH Tests](screenshots/05-ssh-tests.png)

### 6. HTTPS Security Tests — Blocked and Allowed
![HTTPS Blocked and Allowed](screenshots/06-https-blocked-allowed.png)

## Conclusion

This project demonstrates how Extended ACLs can enforce department-level security policies in an enterprise network.

By filtering traffic based on source, destination, protocol, and port number, the network can restrict unauthorized communication while preserving legitimate connectivity.

**Project Status: Completed Successfully.**