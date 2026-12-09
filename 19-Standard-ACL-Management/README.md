# DAY 19 — Standard ACL Management

## Project Overview

This project demonstrates how to configure, apply, verify, and modify Standard IPv4 Access Control Lists (ACLs) in a multi-router network.

The lab uses both numbered and named Standard ACLs to control network access based on source IPv4 addresses. It also demonstrates how to modify an existing named ACL using sequence numbers without removing and recreating the entire access list.

## Technologies & Concepts

- Numbered Standard IPv4 ACLs
- Named Standard IPv4 ACLs
- ACL sequence numbers and modification
- Wildcard masks
- Inbound and outbound ACL application
- ACL verification and traffic testing

## Network Topology

The network consists of three routers (R1, Edge, and R3), four switches, four PCs, and one external server.

The Edge router represents the ISP and does not have any ACLs configured.

### IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0/0 | 192.168.10.1/24 |
| R1 | G0/0/1 | 192.168.20.1/24 |
| R1 | S0/1/0 | 10.1.1.1/30 |
| Edge | S0/1/0 | 10.1.1.2/30 |
| Edge | S0/1/1 | 10.2.2.2/30 |
| Edge | S0/2/1 | 209.165.200.225/27 |
| R3 | G0/0/0 | 192.168.30.1/24 |
| R3 | G0/0/1 | 192.168.40.1/24 |
| R3 | S0/1/1 | 10.2.2.1/30 |
| PC-A | NIC | 192.168.10.3/24 |
| PC-B | NIC | 192.168.20.3/24 |
| PC-C | NIC | 192.168.30.3/24 |
| PC-D | NIC | 192.168.40.3/24 |
| Server | NIC | 209.165.200.254/27 |

## Part 1 — Numbered Standard ACL on R3

A numbered Standard ACL (ACL 1) was configured on R3 to control access to the 192.168.30.0/24 network.

```cisco
access-list 1 remark Allow R1 LANs Access
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 deny any

interface gigabitEthernet 0/0/0
ip access-group 1 out
```

The ACL permits traffic sourced from the R1 LANs and denies other source addresses.

### Verification Results

- PC-A → PC-C: Successful
- PC-B → PC-C: Successful
- PC-D → PC-C: Blocked
- R1 → PC-C: Blocked because the router-generated ping used source address 10.1.1.1, which was not permitted.

## Part 2 — Named Standard ACL on R1

A named Standard ACL called `BRANCH-OFFICE-POLICY` was configured on R1 and applied outbound on G0/0/0.

```cisco
ip access-list standard BRANCH-OFFICE-POLICY
permit host 192.168.30.3
permit 192.168.40.0 0.0.0.255
exit

interface gigabitEthernet 0/0/0
ip access-group BRANCH-OFFICE-POLICY out
```

This ACL permits:
- The specific host PC-C (192.168.30.3).
- The entire 192.168.40.0/24 network.

### Verification Results

- PC-C → PC-A: Successful
- PC-D → PC-A: Successful
- R3 extended ping using source address 192.168.30.1 → PC-A: Blocked because the ACL permits only PC-C's host address from the 192.168.30.0/24 network.

## Part 3 — Modifying the Named ACL

The existing named ACL was modified using sequence numbers to add access for the external server network and explicitly deny all other sources.

```cisco
ip access-list standard BRANCH-OFFICE-POLICY
30 permit 209.165.200.224 0.0.0.31
40 deny any
```

The final ACL entries are:

| Sequence | Rule |
|---|---|
| 10 | permit host 192.168.30.3 |
| 20 | permit 192.168.40.0 0.0.0.255 |
| 30 | permit 209.165.200.224 0.0.0.31 |
| 40 | deny any |

The ACL was updated in place without deleting and recreating it.

### Final Verification

- PC-A → External Server (209.165.200.254): Successful
- `show access-lists`: Confirmed the final ACL entries and sequence numbers.
- `show ip interface gigabitEthernet 0/0/0`: Confirmed the named ACL was applied outbound.

## Key Learning Outcomes

- Understand how Standard ACLs filter traffic using source IPv4 addresses only.
- Configure both numbered and named Standard ACLs.
- Apply ACLs to router interfaces in the correct direction.
- Understand how ACL placement affects which traffic is filtered.
- Modify named ACLs using sequence numbers.
- Verify ACL configurations and test permitted and denied traffic.

## Screenshots

### 1. Network Topology
![Network Topology](screenshots/01-network-topology.png)

### 2. Numbered Standard ACL on R3
![Numbered ACL on R3](screenshots/02-numbered-acl-r3.png)

### 3. Named Standard ACL on R1
![Named ACL on R1](screenshots/03-named-acl-r1.png)

### 4. ACL Verification Tests
![ACL Verification Tests](screenshots/04-acl-verification-tests.png)

### 5. ACL Sequence Modification
![ACL Sequence Modification](screenshots/05-sequence-modification.png)

### 6. External Server Connectivity
![External Server Connectivity](screenshots/06-internet-connectivity.png)

## Project File

`19-Standard-ACL-Management.pka`

---

**DAY 19/30 — Networking Projects Challenge**