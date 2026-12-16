# 🌐 Enterprise Network Infrastructure – Cisco Packet Tracer

## 📌 Project Overview

This project demonstrates the design and configuration of a four-floor enterprise network using Cisco Packet Tracer. The network supports eight departments through VLAN segmentation, inter-VLAN routing, dynamic routing, centralized network services and network security mechanisms.

The main objective is to simulate a secure, scalable and manageable enterprise network infrastructure while applying practical networking concepts and CCNA-level technologies.

## 🎯 Project Objectives

- Design a structured enterprise network infrastructure.
- Implement department-based VLAN segmentation.
- Enable communication between different VLANs and floors.
- Implement dynamic routing using OSPF.
- Provide alternative routing paths during WAN link failures.
- Implement secure remote device management.
- Configure centralized network services and monitoring.
- Protect sensitive departments using access control policies.
- Perform network verification and troubleshooting.

## 🏗️ Network Architecture

![Enterprise Network Topology](Documentation/Network-Topology.png)

The network consists of four floors, each equipped with a dedicated router and access switch. The four routers are interconnected using a ring topology to provide redundant routing paths through OSPF.

A dedicated server VLAN is connected to the third-floor switch to provide centralized network services.

| Component | Quantity |
|---|---:|
| Floors | 4 |
| Cisco 2911 Routers | 4 |
| Cisco 2960-24TT Switches | 4 |
| End-user Computers | 40 |
| Enterprise Servers | 3 |
| Departmental VLANs | 8 |
| Server VLANs | 1 |
| Point-to-Point WAN Links | 4 |
| OSPF Areas | 1 |

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Network Simulation | Cisco Packet Tracer 8.2.2.0400 |
| Layer 2 Switching | VLAN, IEEE 802.1Q Trunking |
| Layer 3 Routing | Router-on-a-Stick, Inter-VLAN Routing |
| Dynamic Routing | OSPF Area 0 |
| IP Addressing | IPv4, /24 LAN, /30 WAN |
| Network Security | ACL, SSH v2, Port Security |
| Switching Security | BPDU Guard, PortFast, Unused Port Shutdown |
| Network Services | DHCP, DNS, HTTP, FTP |
| Network Monitoring | Centralized Syslog, NTP |
| Troubleshooting | Ping, Traceroute, ARP, MAC Address Tables |
| Network Management | Cisco IOS CLI |

## 🏢 Departmental Network Segmentation

Each department is assigned a dedicated VLAN and IPv4 subnet to separate broadcast domains and improve network management.

| Floor | Department | VLAN ID | Network Address | Default Gateway |
|---|---|---:|---|---|
| 1st | Management | 10 | 192.168.10.0/24 | 192.168.10.1 |
| 1st | HR | 20 | 192.168.20.0/24 | 192.168.20.1 |
| 2nd | Finance | 30 | 192.168.30.0/24 | 192.168.30.1 |
| 2nd | Sales | 40 | 192.168.40.0/24 | 192.168.40.1 |
| 3rd | IT | 50 | 192.168.50.0/24 | 192.168.50.1 |
| 3rd | Marketing | 60 | 192.168.60.0/24 | 192.168.60.1 |
| 4th | Operations | 70 | 192.168.70.0/24 | 192.168.70.1 |
| 4th | Administration | 80 | 192.168.80.0/24 | 192.168.80.1 |
| 3rd | Servers | 90 | 192.168.90.0/24 | 192.168.90.1 |
| — | Native/Unused | 999 | Not Assigned | Not Assigned |

## 🔗 WAN Connectivity

The routers are interconnected using point-to-point serial connections with /30 subnetting.

| Connection | Network Address | Router A IP | Router B IP |
|---|---|---|---|
| R1 – R2 | 10.10.10.0/30 | 10.10.10.1 | 10.10.10.2 |
| R2 – R3 | 10.10.10.4/30 | 10.10.10.5 | 10.10.10.6 |
| R3 – R4 | 10.10.10.8/30 | 10.10.10.9 | 10.10.10.10 |
| R4 – R1 | 10.10.10.12/30 | 10.10.10.13 | 10.10.10.14 |

## ⚙️ Core Network Features

### 1. VLAN Segmentation

- Dedicated VLANs for each department.
- Access port configuration for end-user devices.
- Separation of Layer 2 broadcast domains.
- Dedicated VLAN for enterprise servers.

### 2. IEEE 802.1Q Trunking

- Trunk connections between routers and switches.
- Multiple VLANs carried over a single physical connection.
- Restricted allowed VLAN lists.
- Dedicated native VLAN instead of the default VLAN 1.

### 3. Router-on-a-Stick

- Router subinterfaces configured for departmental VLANs.
- IEEE 802.1Q encapsulation.
- Dedicated default gateway for each subnet.
- Communication between different VLANs through Layer 3 routing.

### 4. OSPF Dynamic Routing

- Single-area OSPF architecture using Area 0.
- Unique router IDs for all routers.
- Automatic exchange of routing information.
- Passive interfaces for departmental networks.
- Alternative routing paths through the WAN ring.
- Automatic route recalculation following link failures.

### 5. DHCP Services

- Dedicated DHCP pools for all eight departments.
- Automatic IPv4 address allocation.
- Automatic subnet mask, default gateway and DNS assignment.
- Reserved IP ranges for infrastructure and static devices.

## 🖥️ Enterprise Server Infrastructure

A dedicated server network provides centralized services to the enterprise.

**Server VLAN:** VLAN 90  
**Network:** 192.168.90.0/24  
**Default Gateway:** 192.168.90.1

| Server | IP Address | Services |
|---|---|---|
| Server 01 | 192.168.90.10 | DNS, HTTP |
| Server 02 | 192.168.90.20 | Syslog, NTP |
| Server 03 | 192.168.90.30 | FTP |

### DNS – Domain Name System

Provides internal hostname resolution for enterprise services.

| Domain Name | IP Address |
|---|---|
| www.enterprise.example | 192.168.90.10 |
| logs.enterprise.example | 192.168.90.20 |
| ftp.enterprise.example | 192.168.90.30 |

### HTTP – Internal Web Server

Hosts an internal company web portal that can be accessed using the enterprise domain name.

### FTP – File Transfer Service

Provides centralized file transfer functionality for laboratory testing.

FTP is used for educational purposes. Encrypted file transfer protocols are recommended for production environments.

### Syslog – Centralized Logging

Provides centralized collection of supported system log messages from routers and switches.

- Network event monitoring.
- Configuration change logging.
- Interface status monitoring.
- Security event monitoring.
- Centralized troubleshooting.

### NTP – Network Time Protocol

Provides centralized time synchronization for network infrastructure devices and supports consistent event timestamps.

## 🔐 Network Security

### SSH Secure Remote Management

- SSH version 2 for encrypted remote administration.
- Local username-based authentication.
- RSA key generation.
- Restricted VTY access.
- Remote management permitted only from the IT department.
- Telnet disabled on configured VTY lines.
- Session timeout configuration.

### Access Control Lists

Extended ACLs are used to restrict unauthorized access to sensitive departments.

| Source Department | HR Access | Finance Access |
|---|---|---|
| Management | Allowed | Allowed |
| HR | Local Access | Restricted |
| Finance | Restricted | Local Access |
| Sales | Restricted | Restricted |
| IT | Allowed | Allowed |
| Marketing | Restricted | Restricted |
| Operations | Restricted | Restricted |
| Administration | Restricted | Restricted |

Required DHCP, DNS and HTTP traffic exceptions are included in the proposed security policy.

### Switch Port Security

- Maximum of one MAC address per end-user access port.
- Sticky MAC address learning.
- Restrict violation mode.
- Unauthorized MAC address traffic filtering.

### Additional Security Mechanisms

- BPDU Guard on end-user access ports.
- PortFast for end-user connectivity.
- Shutdown of unused switch ports.
- Dedicated native VLAN.
- Password protection for network devices.
- Restricted trunk VLAN membership.

## 📡 Network Redundancy and Availability

The four routers are connected in a ring topology.

Under normal conditions, OSPF calculates the shortest available routing paths between departmental networks.

If a single WAN connection fails, OSPF recalculates the routing table and selects an alternative available path.

Example:

**Normal routing path:** R1 → R2 → R3

**Alternative routing path:** R1 → R4 → R3

This design demonstrates dynamic routing convergence and WAN link redundancy.

## 🚀 Installation and Implementation

### Prerequisites

- Cisco Packet Tracer 8.2.2.0400.
- Basic knowledge of Cisco IOS commands.
- Understanding of IPv4 addressing, VLANs and routing.

### Implementation Steps

1. Download or clone this repository.
2. Open the network simulation file if available, or create the topology using the provided network diagram.
3. Install HWIC-2T serial modules in the routers.
4. Connect routers, switches, computers and servers according to the network topology.
5. Apply the router and switch configuration files.
6. Configure end-user devices using DHCP or static IP addressing.
7. Configure enterprise server services.
8. Verify VLANs, trunking, inter-VLAN routing and OSPF connectivity.
9. Test routing redundancy before applying access restrictions.
10. Configure SSH, ACLs, port security and monitoring.
11. Perform final connectivity and security testing.
12. Save the Packet Tracer simulation and document the results.

## 🔍 Network Verification and Troubleshooting

### Switch Verification Commands

```cisco
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
show spanning-tree
show port-security
show port-security address
show ip interface brief
show running-config
```

### Router Verification Commands

```cisco
show ip interface brief
show ip route
show ip route ospf
show ip ospf neighbor
show ip protocols
show ip dhcp binding
show ip arp
show access-lists
show running-config
```

### Network Monitoring Commands

```cisco
show logging
show clock
show ntp associations
show ntp status
```

### Connectivity Testing

```bash
ping 192.168.50.1
ping 192.168.90.10
ping 192.168.90.20
tracert 192.168.90.10
```

### Secure Remote Access Testing

```bash
ssh -l netadmin 192.168.10.1
```

Some Cisco IOS commands may not be supported by all simulated devices in Packet Tracer.

## 🧪 Testing and Validation

| Test Scenario | Expected Result |
|---|---|
| Same-VLAN Communication | Successful |
| PC-to-Default-Gateway Connectivity | Successful |
| Inter-VLAN Communication | Successful where permitted |
| Inter-Floor Communication | Successful where permitted |
| OSPF Neighbor Formation | FULL State |
| Dynamic Route Learning | Successful |
| WAN Link Failure | Alternative Route Available |
| DHCP Address Allocation | Successful |
| DNS Name Resolution | Successful where permitted |
| Internal Web Server Access | Successful where permitted |
| FTP Access from IT | Successful |
| SSH Access from IT | Allowed |
| SSH Access from Other Departments | Denied |
| Unauthorized HR Access | Blocked |
| Unauthorized Finance Access | Blocked |
| Port Security Violation | Unauthorized Traffic Dropped |
| Centralized Syslog | Log Messages Received |
| NTP Synchronization | Successful |

Actual test results and supporting evidence are maintained in the Testing and Screenshots directories.

## 📸 Project Screenshots

The following screenshots provide supporting evidence for the network implementation and verification process.

- Complete enterprise network topology.
- VLAN configuration and verification.
- IEEE 802.1Q trunk configuration.
- Router subinterface configuration.
- OSPF neighbor relationships.
- OSPF routing tables.
- End-to-end connectivity testing.
- WAN link failure and routing recovery.
- DHCP address allocation.
- SSH remote administration.
- ACL security testing.
- Switch port security verification.
- Internal web portal.
- DNS name resolution.
- Centralized Syslog monitoring.
- NTP synchronization.

## 📚 Project Documentation

- [Network Topology](Documentation/Network-Topology.png)
- [IP Addressing Table](Documentation/IP-Addressing-Table.pdf)
- [Network Security Policy](Documentation/Network-Security-Policy.pdf)
- [Project Report](Documentation/Project-Report.pdf)
- [Connectivity Testing](Testing/Connectivity-Tests.md)
- [OSPF Failover Testing](Testing/OSPF-Failover-Tests.md)
- [Security Testing](Testing/Security-Tests.md)

## 💡 Skills Demonstrated

### Networking

- Enterprise network design.
- IPv4 addressing and subnetting.
- VLAN configuration and network segmentation.
- Layer 2 switching.
- Inter-VLAN routing.
- OSPF dynamic routing.
- Network redundancy and routing convergence.

### Network Security

- Access control policy implementation.
- Secure remote device administration.
- Layer 2 security mechanisms.
- Departmental access restrictions.
- Network device hardening.

### Network Administration

- Cisco IOS configuration.
- DHCP and DNS administration.
- Enterprise server configuration.
- Centralized logging and monitoring.
- Network time synchronization.
- Configuration management.

### Troubleshooting

- Layer 2 and Layer 3 troubleshooting.
- Routing table analysis.
- OSPF adjacency troubleshooting.
- ARP and MAC address table analysis.
- Network service troubleshooting.
- Connectivity and security validation.

## ⚠️ Project Limitations

- The network is simulated using Cisco Packet Tracer rather than physical enterprise hardware.
- Each floor has a single router and switch, creating potential single points of failure.
- Packet Tracer supports only a subset of Cisco IOS functionality.
- The HR and Finance ACLs are stateless and may restrict return traffic.
- Serial WAN connections are used for educational purposes.
- FTP does not provide encrypted file transfer.
- Laboratory credentials must not be reused in production environments.

## 🔮 Future Improvements

- Hierarchical enterprise network architecture.
- Redundant Layer 3 core switches.
- HSRP gateway redundancy.
- EtherChannel link aggregation.
- Rapid Spanning Tree Protocol.
- Dedicated management VLAN.
- DHCP Snooping and Dynamic ARP Inspection.
- AAA authentication using RADIUS or TACACS+.
- Firewall integration.
- IPv6 dual-stack implementation.
- SNMP-based network monitoring.
- External monitoring integration using Zabbix.
- Centralized security monitoring using Wazuh.
- VPN connectivity for remote branches.

## 📊 Project Status

**Implementation and validation in progress**

Network architecture, addressing plans, configuration files and documentation have been prepared. Final simulation testing and verification evidence will be updated as implementation is completed.

## 👨‍💻 About the Project

This project was developed as a hands-on networking laboratory to strengthen practical knowledge of enterprise networking, network infrastructure, network security and system administration.

It demonstrates the application of CCNA-level networking concepts in a structured enterprise environment.

## 🏷️ Keywords

`Cisco` `Packet-Tracer` `CCNA` `Enterprise-Networking` `VLAN` `OSPF` `Inter-VLAN-Routing` `Network-Security` `SSH` `ACL` `DHCP` `DNS` `Syslog` `NTP` `Port-Security` `Network-Infrastructure` `Network-Administration` `Network-Troubleshooting`
