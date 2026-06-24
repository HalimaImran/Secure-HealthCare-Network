# 🏥 Secure Healthcare Network

## 📌 Project Overview

This project presents the design and implementation of a Secure Healthcare Network using Cisco Packet Tracer.

The network was developed for a healthcare organization operating across multiple floors and departments, focusing on:

- Security
- Scalability
- High Availability
- Redundancy
- Performance

The design follows a hierarchical network model and incorporates enterprise-level networking technologies.

---

## 🎯 Objectives

- Design a secure healthcare infrastructure
- Implement network segmentation using VLANs
- Configure secure communication between departments
- Ensure redundancy and failover mechanisms
- Provide wireless connectivity and VoIP services
- Enable secure access to cloud resources

---

## 🛠 Technologies Used

- Cisco Packet Tracer
- VLAN
- Inter-VLAN Routing
- OSPF
- HSRP
- DHCP
- NAT
- Cisco ASA Firewall
- Wireless LAN Controller (WLC)
- CAPWAP
- VoIP
- EtherChannel (LACP)
- STP PortFast
- BPDU Guard

---

## 🏗 Network Architecture

The healthcare organization is distributed across three floors:

### Floor 35
- Pharmacy
- Medical Laboratory
- Reception
- Guest Area

### Floor 36
- Doctors & Consultancy
- Procurement
- HR
- Finance

### Floor 37
- Internal Auditors
- Corporate Functions
- IT Department

---

## 🌐 Network Segmentation

| VLAN | Purpose | Network |
|--------|----------|----------|
| 10 | LAN | 192.168.0.0/20 |
| 50 | WLAN | 10.10.0.0/16 |
| 99 | VoIP | 172.16.0.0/20 |
| DMZ | Servers | 10.20.10.0/26 |

---

## 🔐 Security Features

- Cisco ASA Firewall
- Network Segmentation
- Access Control Lists (ACLs)
- NAT Configuration
- BPDU Guard
- PortFast
- SSH Remote Access
- DMZ Deployment
- DHCP Relay (IP Helper)

---

## 📡 Wireless Infrastructure

- Wireless LAN Controller (WLC)
- Lightweight Access Points (LAPs)
- CAPWAP Management

### Wireless Networks

| SSID | Purpose |
|--------|----------|
| Internal Network | Employees |
| Guest | Visitors |
| Corporate | Corporate Users |
| External Audit | Auditors |

---

## ☎ VoIP Implementation

Features:

- Dedicated Voice VLAN (99)
- DHCP for IP Phones
- Cisco Telephony Service
- Extension Numbers (3001-3020)

---

## 🔄 High Availability

### HSRP
Provides gateway redundancy and failover between Layer-3 switches.

### EtherChannel (LACP)
Combines multiple physical links into a single logical link for:

- Increased bandwidth
- Redundancy
- Load balancing

---

## ☁ Cloud Connectivity

The network is connected to cloud infrastructure to provide:

- Business Continuity
- Remote Resource Access
- Cloud-Based Services

---

## 📂 Files Included

- Secure Healthcare Network Packet Tracer File (.pkt)
- Project Report (.pdf)
- README Documentation

---

## 👨‍💻 Team Members

### Muhammad Faizan Ali
BS Cyber Security
HITEC University Taxila

### Halima Imran
BS Cyber Security
HITEC University Taxila

---

## 📜 License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2026 Muhammad Faizan Ali

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files to deal in the Software
without restriction.
```

---

## ⭐ Future Improvements

- IDS/IPS Integration
- VPN Deployment
- Zero Trust Architecture
- SIEM Integration
- Cloud Security Monitoring

---