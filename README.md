# Enterprise Multi-Building Network Infrastructure Design and Implementation

A Cisco Packet Tracer project focused on designing and simulating an enterprise network infrastructure that connects multiple buildings through interconnected routers, switches, structured Ethernet cabling, and fiber-optic backbone connections.

## Project Overview

This project demonstrates the planning, design, and simulation of a multi-building network infrastructure using Cisco Packet Tracer. It focuses on establishing reliable communication between different buildings while organizing network devices, managing connectivity, and implementing logical network segmentation.

The network follows a hierarchical network architecture in which routers serve as interconnection points between different building networks, while switches provide connectivity for computers and other end devices within each building.

Unlike a network design that focuses only on logical device connections, this project also utilizes Cisco Packet Tracer's **Physical Workspace** to represent the actual physical deployment of network infrastructure across multiple buildings.

The physical design considers structured copper cabling for local device connections and single-mode fiber-optic cabling for router-to-router connections between buildings. Each switch is also intended to have VLAN configurations to support logical network segmentation and better network organization.

The project aims to demonstrate how an enterprise network can be planned, organized, and simulated from its logical topology down to its physical building-to-building infrastructure.

## Project Objectives

- Design and simulate an interconnected network infrastructure across multiple buildings.
- Establish communication between different building networks through interconnected routers.
- Implement structured Ethernet cabling for PC-to-switch and switch-to-router connections.
- Utilize single-mode fiber-optic connections for router-to-router communication.
- Configure VLANs on individual switches to logically separate network segments.
- Organize network devices and connections using Cisco Packet Tracer's Physical Workspace.
- Understand the relationship between logical network topology and physical network infrastructure.
- Develop practical knowledge of enterprise networking, network configuration, and infrastructure planning.
- Perform connectivity testing and troubleshooting to evaluate network communication.

## Technologies and Tools

| Technology / Equipment | Purpose |
|---|---|
| Cisco Packet Tracer | Network design, configuration, and simulation |
| Routers | Interconnecting different building networks |
| Managed Switches | Connecting end devices and implementing VLANs |
| Desktop Computers | End devices for network communication |
| Copper Straight-Through Cable | Connecting PCs to switches and switches to routers |
| Single-Mode Fiber Optic Cable | Building-to-building router interconnections |
| VLAN | Logical network segmentation |
| IPv4 Addressing | Identifying network devices and segments |
| Physical Workspace | Representing the physical building infrastructure |

## Network Architecture

The project implements a hierarchical network structure that connects multiple buildings through a centralized network infrastructure.

The architecture consists of interconnected routers, distribution connections, and access switches that provide network connectivity to end devices.

### 1. Hierarchical Network Design

The network uses a hierarchical approach to organize network devices and connections into different functional levels.

**Core Network Layer**

The core layer provides the main communication backbone between different building networks. Routers are interconnected to establish communication paths between separate network segments.

**Distribution Layer**

The distribution layer connects network segments and provides an intermediate connection between the core infrastructure and access network devices.

**Access Layer**

The access layer consists of switches that connect desktop computers and other end devices to the network. Each switch is intended to support VLAN configurations for organizing connected devices into logical network segments.

### 2. Logical Network Topology

The logical topology represents how routers, switches, and end devices communicate with one another.

It provides an overview of:
- Router-to-router connections.
- Switch-to-router communication.
- PC-to-switch connectivity.
- IP addressing and network segments.
- VLAN-based network organization.
- Communication between different buildings.

### 3. Physical Network Infrastructure

The Physical Workspace in Cisco Packet Tracer represents the actual network deployment across multiple buildings.

Each building serves as a physical location containing networking equipment, including routers, switches, and end devices.

The physical design considers:
- Building-to-building network connections.
- Network device placement.
- Structured Ethernet cabling.
- Fiber-optic backbone connections.
- Cable distance requirements.
- Physical organization of network equipment.

## Physical Network Requirements

The project follows specific physical infrastructure requirements to represent a practical enterprise network deployment.

### 1. Copper Ethernet Cabling

**Cable Type:** Copper Straight-Through Ethernet Cable

**Maximum Channel Length:** 100 meters

Copper straight-through Ethernet cables are used for local network connections between end devices, switches, and routers.

Required connections:
- PC to Switch
- Switch to Router

These connections establish the wired network infrastructure within each building.

The 100-meter Ethernet channel limit is considered when planning cable placement and network device locations. This helps ensure that copper connections remain within standard Ethernet distance limitations.

### 2. Fiber-Optic Backbone Connections

**Cable Type:** Single-Mode Fiber Optic Cable

**Required Connections:** Router to Router

Single-mode fiber-optic cabling is used for interconnecting routers across different buildings.

These connections serve as the backbone infrastructure responsible for carrying network communication between building locations.

Fiber-optic connections are considered for building-to-building communication because they support longer-distance network connections than standard copper Ethernet cabling.

The use of single-mode fiber also introduces practical concepts related to enterprise backbone infrastructure and optical network connectivity.

### 3. VLAN Configuration

Each switch is required to have VLAN configurations to provide logical separation between connected network devices.

VLANs (Virtual Local Area Networks) allow a physical network infrastructure to be divided into multiple logical network segments.

The VLAN implementation involves:
- Creating VLANs on individual switches.
- Assigning switch ports to their corresponding VLANs.
- Organizing connected computers into appropriate network segments.
- Configuring trunk ports where multiple VLANs need to traverse a connection.
- Implementing inter-VLAN routing when communication between separate VLANs is required.

This configuration helps improve network organization, traffic management, and logical separation between different groups of devices.

## Network Implementation

The project is organized into several implementation stages to ensure that both the logical and physical network designs are properly planned.

### Stage 1: Network Topology Design

The initial stage involves designing the logical network topology by arranging routers, switches, and end devices according to the planned network architecture.

The connections between devices are established to represent the communication paths within and between different building networks.

### Stage 2: Physical Workspace Configuration

The network is organized using Cisco Packet Tracer's Physical Workspace.

Buildings and their corresponding networking equipment are arranged to represent the intended physical deployment.

This stage focuses on understanding how network devices are distributed across different locations and how the physical infrastructure connects them.

### Stage 3: Structured Cabling Implementation

The required cable types are considered when establishing network connections.

Copper straight-through cables are used for PC-to-switch and switch-to-router connections, while single-mode fiber-optic connections are designated for router-to-router interconnections.

Cable distance requirements are also considered when planning the physical network layout.

### Stage 4: IP Addressing Configuration

IP addresses are assigned to network interfaces and end devices based on the network addressing plan.

Proper IP addressing is necessary to identify devices, organize network segments, and establish communication between different building networks.

### Stage 5: VLAN Configuration

VLANs are configured on individual switches to organize connected devices into separate logical network segments.

Switch ports are assigned to their corresponding VLANs, and trunk connections are configured where required.

### Stage 6: Router Configuration and Network Interconnection

Routers are configured to provide communication between different network segments and building locations.

Appropriate routing configurations are required to allow devices from different networks to communicate.

### Stage 7: Network Testing and Troubleshooting

The final stage involves testing network connectivity and checking whether devices can communicate across their respective network segments.

Potential configuration issues are identified and addressed through network troubleshooting procedures.

## Network Testing and Verification

Network testing is important for determining whether the infrastructure is functioning as intended.

The following commands can be used during implementation and verification:

| Command | Purpose |
|---|---|
| `ping` | Tests connectivity between network devices |
| `ipconfig` | Displays IP configuration on Windows end devices |
| `tracert` | Identifies the route taken by network packets |
| `show vlan brief` | Displays configured VLANs and assigned ports |
| `show interfaces trunk` | Checks configured trunk connections |
| `show ip interface brief` | Displays router interface addresses and statuses |
| `show ip route` | Displays the router's routing table |

The following connectivity scenarios should be tested:

- Communication between computers within the same VLAN.
- Communication between different VLANs when inter-VLAN routing is configured.
- Communication between devices located in different buildings.
- Connectivity between interconnected routers.
- Verification of assigned IP addresses and network interfaces.

## Project Documentation

The repository includes documentation and supporting files that describe the network design and implementation.

The documentation may include:

- Logical network topology diagrams.
- Physical building-to-building network layout.
- Network device configurations.
- VLAN configuration records.
- IP addressing documentation.
- Cable requirements and network connections.
- Connectivity testing screenshots.
- Cisco Packet Tracer project file.

## Skills Demonstrated

Through this project, the following networking and technical concepts are explored:

- Enterprise Network Infrastructure Design
- Multi-Building Network Architecture
- Hierarchical Network Topology
- Cisco Packet Tracer Simulation
- Logical and Physical Network Planning
- IPv4 Addressing and Configuration
- Structured Ethernet Cabling
- Single-Mode Fiber-Optic Networking
- VLAN Configuration and Network Segmentation
- Router and Switch Fundamentals
- LAN and WAN Networking
- Network Connectivity Testing
- Network Troubleshooting
- Physical Network Infrastructure Planning

## Learning Outcomes

This project provides practical experience in understanding how enterprise network infrastructures are designed and organized across multiple physical locations.

It demonstrates the importance of selecting appropriate cabling technologies, organizing network devices, implementing VLAN segmentation, and establishing communication between different network segments.

It also strengthens the understanding of how logical network topology relates to physical infrastructure, particularly when designing networks that connect multiple buildings.

By using both the Logical and Physical Workspaces in Cisco Packet Tracer, the project explores not only how network devices communicate but also how networking equipment and cabling can be organized in a real-world deployment.

## Future Improvements

Potential improvements and additional implementations include:

- Implement dynamic routing protocols such as OSPF.
- Configure inter-VLAN routing.
- Implement Spanning Tree Protocol (STP).
- Configure Access Control Lists (ACLs).
- Implement network redundancy and failover mechanisms.
- Introduce network monitoring and management.
- Improve network security through appropriate access control policies.
- Develop a more detailed physical cabling and equipment placement plan.

## Project Information

| Detail | Description |
|---|---|
| Project Name | Enterprise Multi-Building Network Infrastructure |
| Project Category | Networking and IT Infrastructure |
| Network Environment | Multi-Building |
| Architecture | Hierarchical Network Design |
| Simulation Software | Cisco Packet Tracer |
| Logical Workspace | Network Topology Design |
| Physical Workspace | Building-to-Building Infrastructure |
| Ethernet Cabling | Copper Straight-Through |
| Fiber Connection | Single-Mode Fiber Optic |
| Network Segmentation | VLAN |
| Project Status | Design and Simulation |

---

**Author:** John Clarke Ballega

**Field:** Bachelor of Science in Information Technology

**Career Interests:** Aspiring Machine Learning Engineer & Full-Stack Developer

**Project Purpose:** Academic Learning, Practical Networking Experience, and Technical Portfolio Development.
