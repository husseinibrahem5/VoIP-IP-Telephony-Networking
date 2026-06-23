# VoIP IP Telephony Networking – Enterprise Network Design

📌 Project Overview

This project is a complete Enterprise VoIP-enabled network design built using Cisco Packet Tracer.

It simulates a real-world multi-department organization network with IP Telephony (VoIP), VLAN segmentation, dynamic routing, and centralized services.

The network follows a hierarchical and scalable design approach to ensure efficient communication, reliability, and structured traffic separation between data and voice networks.

---
## Notes
This is a test update.

🏢 Network Scenario
The organization consists of multiple departments:

- Finance Department  
- Human Resources Department  
- Sales Department  
- ICT Department (Server Side)

Each department supports:

- Data Network (PCs)
- Voice Network (IP Telephony)

The ICT department hosts centralized services:

- DHCP Server (Data Network)
- DNS Server
- HTTP Server
- Email Server

---

⚙️ Technologies Implemented

- Hierarchical Network Design
- VLAN Segmentation (Data & Voice)
- Router-on-a-Stick Inter-VLAN Routing
- Voice VLAN (VLAN 100 for IP Phones)
- DHCP (Router-based for Voice / Server-based for Data)
- OSPF Dynamic Routing Protocol
- VoIP (Cisco Call Manager Express)
- Dial Peering between Routers
- SSH Secure Remote Access
- Static IP Assignment for Servers

---

🌐 IP Addressing

- Data Network: `192.168.100.0/24` (Subnetted per department)  
- Voice Network: `172.16.100.0/24`  
- WAN Links: `10.10.10.0/24`

Each department is assigned a dedicated subnet for proper segmentation and routing efficiency.

---

🔁 Routing Protocol

OSPF (Open Shortest Path First) is used across all routers to ensure:

- Fast convergence  
- Network redundancy  
- Scalable routing architecture  
- Efficient route sharing between departments  

---

📞 VoIP Configuration

Dial Plan:

- Finance: 1xx (101–199)  
- HR: 2xx (201–299)  
- Sales: 3xx (301–399)  
- ICT: 4xx (401–499)

IP Phones automatically register and communicate across departments using VoIP dial peers.

---

🔐 Security Features

- SSH enabled for remote device management  
- Console and Enable password protection  
- Password encryption enabled  
- Security banners configured  
- IP domain lookup disabled  

---

🖧 Network Features

- VLAN-based segmentation  
- Inter-VLAN routing via router-on-a-stick  
- DHCP for dynamic IP assignment  
- OSPF routing between routers  
- Full VoIP communication between departments  
- End-to-end connectivity across all subnets  

---

📷 Screenshots

### 🖥️ Network Topology
![Topology](Screenshots/Topology.png)

---

### 📡 DHCP Verification
![DHCP](Screenshots/DHCP.png)

---

### 🔁 OSPF Routing Table
![OSPF](Screenshots/OSPF.png)

---

### 📞 VoIP Call Test
![VoIP Call](Screenshots/VoIP_Call.png)

---

🛠️ Tools Used

- Cisco Packet Tracer

---

📌 Skills Demonstrated

- Enterprise Network Design  
- VLAN & Subnetting  
- Routing & Switching (OSPF)  
- VoIP (IP Telephony)  
- Network Security  
- Troubleshooting & Verification  

---

🚀 Project Status

✔ Fully Designed and Implemented  
✔ All Services Tested  
✔ End-to-End Communication Verified  

---

👨‍💻 Author

Hussein Ibrahem  
IT Support Specialist | CCNA | Networking & Infrastructure | AI-Assisted Troubleshooting

🔗 LinkedIn: https://www.linkedin.com/in/hussein-ibrahem5/
