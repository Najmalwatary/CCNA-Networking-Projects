# 23 - Configure PAT (Port Address Translation)

## Project Overview

This project demonstrates two implementations of Port Address Translation (PAT) using Cisco Packet Tracer.

The lab focuses on allowing multiple internal devices to access an external web server while sharing public IP addresses through different PAT configurations.

Two routers are configured using different methods:

- **R1:** Dynamic NAT with Overload using a NAT Pool.
- **R2:** PAT using the Outside Interface IP Address.

## Objectives

- Configure Dynamic NAT with Overload using a NAT Pool.
- Configure PAT using an Interface.
- Configure NAT Inside and Outside interfaces.
- Verify NAT translations and statistics.
- Compare both PAT implementations.

## Network Configuration

### R1 - Dynamic NAT with Overload

| Parameter | Configuration |
|---|---|
| Router | R1 |
| Internal Network | 172.16.0.0/16 |
| NAT Pool Name | ANY_POOL_NAME |
| Public IP Range | 209.165.200.233 - 209.165.200.234 |
| Subnet Mask | 255.255.255.252 |
| Outside Interface | Serial0/1/0 |
| Inside Interfaces | GigabitEthernet0/0/0, GigabitEthernet0/0/1 |
| NAT Method | Dynamic NAT with Overload |

### R2 - PAT Using Interface

| Parameter | Configuration |
|---|---|
| Router | R2 |
| Internal Network | 172.17.0.0/16 |
| Outside Interface | Serial0/1/1 |
| Inside Interfaces | GigabitEthernet0/0/0, GigabitEthernet0/0/1 |
| Public IP Address | 209.165.202.130 |
| NAT Method | PAT using Interface |

### External Server

- Server Name: Server1
- Server IP Address: 209.165.201.5
- Service: HTTP

## Configuration Summary

### 1. R1 - Dynamic NAT with Overload

Configured an access control list to permit internal traffic:

```cisco
access-list 1 permit 172.16.0.0 0.0.255.255
```

Created a NAT Pool:

```cisco
ip nat pool ANY_POOL_NAME 209.165.200.233 209.165.200.234 netmask 255.255.255.252
```

Associated the ACL with the NAT Pool and enabled Overload:

```cisco
ip nat inside source list 1 pool ANY_POOL_NAME overload
```

Configured NAT interfaces:

```cisco
interface s0/1/0
 ip nat outside

interface g0/0/0
 ip nat inside

interface g0/0/1
 ip nat inside
```

### 2. R2 - PAT Using Interface

Configured an access control list:

```cisco
access-list 2 permit 172.17.0.0 0.0.255.255
```

Configured PAT using the outside interface:

```cisco
ip nat inside source list 2 interface s0/1/1 overload
```

Configured NAT interfaces:

```cisco
interface s0/1/1
 ip nat outside

interface g0/0/0
 ip nat inside

interface g0/0/1
 ip nat inside
```

## Verification and Results

The implementation was verified using the following commands:

```cisco
show ip nat translations
show ip nat statistics
```

### R1 Verification Results

- All four internal devices successfully accessed Server1.
- All devices shared the public IP address `209.165.200.233`.
- Four NAT translations were created.
- Only one address from the NAT Pool was allocated.
- Dynamic mappings were successfully displayed.

### R2 Verification Results

- All four internal devices successfully accessed Server1.
- All devices shared the interface IP address `209.165.202.130`.
- Four NAT translations were created.
- Different port numbers were used to distinguish internal connections.
- No Dynamic Mappings were displayed because PAT was configured using the outside interface rather than a NAT Pool.

### Overall Results

| Verification | R1 | R2 |
|---|---|---|
| Internal Devices Tested | 4 | 4 |
| Successful Connections | 4 | 4 |
| NAT Translations | 4 | 4 |
| PAT Overload | Successful | Successful |
| Dynamic Mappings | Available | Not Displayed |

**Final Result: 8 out of 8 devices successfully accessed the external web server.**

## Questions and Answers

**Q1: Were all connections successful on R1?**

Yes. All four internal devices successfully accessed Server1 using Dynamic NAT with Overload.

**Q2: Were all connections successful on R2?**

Yes. All four internal devices successfully accessed Server1 using PAT with the outside interface.

**Q3: Why doesn't R2 list any dynamic mappings?**

Because R2 uses the outside interface IP address directly for PAT instead of using a NAT Pool. Therefore, no dynamic NAT Pool mappings are displayed.

## Screenshots

### 1. Network Topology

![Network Topology](screenshots/01-network-topology.png)

### 2. R1 - Dynamic NAT with Overload

![R1 Dynamic NAT with Overload](screenshots/02-r1-dynamic-nat-overload.png)

### 3. R1 - NAT Statistics

![R1 NAT Statistics](screenshots/03-r1-nat-statistics.png)

### 4. R2 - PAT Interface Verification

![R2 PAT Interface Verification](screenshots/04-r2-pat-interface.png)

## Technologies Used

- Cisco Packet Tracer
- Port Address Translation (PAT)
- Dynamic NAT with Overload
- NAT Pool
- Access Control Lists (ACLs)
- NAT Inside and Outside Interfaces

---

**Project 23/30 - CCNA 2 Networking Projects Challenge**

