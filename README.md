# 🏥 Secure Healthcare Network

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)

## 📌 Project Overview

This project presents the design and implementation of a highly **Secure Healthcare Network** using **Cisco Packet Tracer**. 

The network was developed exclusively for a healthcare organization operating across multiple floors and departments. The primary focus of this design is on ensuring robust **Security**, **Scalability**, **High Availability**, **Redundancy**, and **Performance**. The design follows a standard hierarchical network model and incorporates advanced enterprise-level networking technologies to meet modern hospital requirements.

---

## 📑 Table of Contents
- [Objectives](#-objectives)
- [Technologies Used](#-technologies-used)
- [Network Architecture](#-network-architecture)
- [Network Features](#-network-features)
  - [Network Segmentation](#-network-segmentation)
  - [Security Features](#-security-features)
  - [Wireless Infrastructure](#-wireless-infrastructure)
  - [VoIP Implementation](#-voip-implementation)
  - [High Availability](#-high-availability)
  - [Cloud Connectivity](#-cloud-connectivity)
- [Files Included](#-files-included)
- [Team Members](#-team-members)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 🎯 Objectives
- Design a secure healthcare infrastructure.
- Implement network segmentation using VLANs to isolate sensitive departments.
- Configure secure communication between inter-departmental zones.
- Ensure redundancy and failover mechanisms for high availability.
- Provide secure wireless connectivity and reliable VoIP services.
- Enable secure and restricted access to external cloud resources.

---

## 🛠 Technologies Used
- **Cisco Packet Tracer** - Simulation Environment
- **VLAN & Inter-VLAN Routing** - Network Segmentation
- **OSPF** - Dynamic Routing
- **HSRP** - High Availability & Gateway Redundancy
- **DHCP & NAT** - IP Management and Translation
- **Cisco ASA Firewall** - Network Perimeter Security
- **Wireless LAN Controller (WLC) & CAPWAP** - Wireless Networking
- **VoIP** - Voice over IP Communications
- **EtherChannel (LACP)** - Link Aggregation
- **STP PortFast & BPDU Guard** - Layer 2 Security

---

## 🏗 Network Architecture
The healthcare organization is distributed logically and physically across three floors:

### Floor 35
- 🏥 Pharmacy
- 🔬 Medical Laboratory
- 🛎️ Reception
- 🛋️ Guest Area

### Floor 36
- 🩺 Doctors & Consultancy
- 📦 Procurement
- 🧑‍💼 HR
- 💰 Finance

### Floor 37
- 📊 Internal Auditors
- 🏢 Corporate Functions
- 💻 IT Department

---

## 🌟 Network Features

### 🌐 Network Segmentation
| VLAN | Purpose | Network |
|------|---------|---------|
| **10** | LAN | 192.168.0.0/20 |
| **50** | WLAN | 10.10.0.0/16 |
| **99** | VoIP | 172.16.0.0/20 |
| **DMZ** | Servers | 10.20.10.0/26 |

### 🔐 Security Features
- **Cisco ASA Firewall:** Perimeter defense separating internal network from outside.
- **Access Control Lists (ACLs):** Restricting traffic flows between subnets.
- **DMZ Deployment:** Secure zone for public-facing servers.
- Additional features: NAT Configuration, BPDU Guard, PortFast, SSH Remote Access, DHCP Relay.

### 📡 Wireless Infrastructure
Managed centrally via a **Wireless LAN Controller (WLC)** and Lightweight Access Points (LAPs) utilizing CAPWAP. 

| SSID | Purpose |
|------|---------|
| **Internal Network** | Employees & Staff |
| **Guest** | Visitors & Patients |
| **Corporate** | Corporate Users |
| **External Audit** | Authorized Auditors |

### ☎ VoIP Implementation
- Dedicated Voice VLAN (99).
- DHCP configuration for IP Phones.
- Cisco Telephony Service with extension numbers ranging from 3001-3020.

### 🔄 High Availability
- **HSRP:** Provides gateway redundancy and failover between Layer-3 switches, ensuring no single point of failure at the gateway level.
- **EtherChannel (LACP):** Combines multiple physical links into a single logical link for increased bandwidth, redundancy, and load balancing.

### ☁ Cloud Connectivity
Integrated with cloud infrastructure for Business Continuity, Disaster Recovery, Remote Resource Access, and scalable Cloud-Based Services.

---

## 📂 Files Included
- `Secure-Healthcare-Network.pkt` - Cisco Packet Tracer simulation file
- `Secure-Healthcare-Network-Report.docx` - Detailed project report documentation

---

## 👨‍💻 Team Members
- **Muhammad Faizan Ali** - BS Cyber Security, HITEC University Taxila
- **Halima Imran** - BS Cyber Security, HITEC University Taxila

---

## ⭐ Future Improvements
- [ ] IDS/IPS Integration for real-time threat detection
- [ ] VPN Deployment for secure remote work
- [ ] Zero Trust Architecture implementation
- [ ] SIEM Integration for centralized logging
- [ ] Enhanced Cloud Security Monitoring

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.