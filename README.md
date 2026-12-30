# Cisco Packet Tracer – Department Network Design

## Project Overview

This project demonstrates the design and simulation of a small departmental network using Cisco Packet Tracer. The network connects two departments, Accounts and Delivery, through a router to enable communication between devices in both departments.

## Objectives

- Design a network connecting two separate departments.
- Implement IPv4 subnetting using the given network address.
- Configure appropriate IP addresses, subnet masks and default gateways.
- Establish connectivity between departments using a router.
- Verify network connectivity using ping tests.

## Network Topology

The network consists of two departmental LANs connected through a central router.

- **Accounts Department:** 2 PCs, 1 printer and 1 switch.
- **Delivery Department:** 2 PCs, 1 printer and 1 switch.
- **Router:** Connects both departmental networks.

## Network Addressing and Subnetting

**Given Network Address:** `192.168.40.0/24`

The original network is divided into two subnets using a `/25` subnet mask.

**Subnet Mask:** `255.255.255.128`

| Network Details | Accounts | Delivery |
|---|---|---|
| Network Address | 192.168.40.0 | 192.168.40.128 |
| Subnet Mask | 255.255.255.128 | 255.255.255.128 |
| First Usable IP | 192.168.40.1 | 192.168.40.129 |
| Last Usable IP | 192.168.40.126 | 192.168.40.254 |
| Broadcast Address | 192.168.40.127 | 192.168.40.255 |

Detailed subnetting calculations are available in the **Documentation** folder.

## Devices and Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switches
- PCs and Printers
- IPv4 Addressing
- Subnetting
- Router Configuration
- Ping Connectivity Testing

## Connectivity Testing

Connectivity between the Accounts and Delivery departments was tested using the `ping` command.

Successful ping replies confirmed communication between devices belonging to the two different departmental networks.

## Project Files

- **Packet-Tracer-File:** Contains the Cisco Packet Tracer project file (`.pkt`).
- **Screenshots:** Contains network topology and ping connectivity screenshots.
- **Documentation:** Contains subnetting calculations and IP addressing details.

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing basic LAN topologies.
- Understanding IPv4 subnetting and IP address allocation.
- Configuring routers and switches.
- Understanding communication between different networks.
- Testing network connectivity using command-line tools.

## Author

**Dhruv Tiple**

This project was developed as a practical networking exercise to understand network design, subnetting and interdepartment communication using Cisco Packet Tracer.
