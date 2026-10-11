
# NVIDIA Regional R&D and Production Hub Network

<img width="768" height="512" alt="Floorplan-with guest room" src="https://github.com/user-attachments/assets/9a0f54e0-da8b-49dd-a6fd-bba8f9a9818c" />
<br>

**Project ID:** NVIDIA-REG-RD-2026-1106  
**Submission Date:** 1 July 2026  
**Prepared By:** Full Duplex Project Team  
<br>

- [Contract](https://docs.google.com/document/d/1Ks74eqsB0w7LxncrHW6qD2IMFyX4o0-hGKK9uopa_4g/edit?tab=t.0#heading=h.40w1m9rmh5i4)



---

## 1. Executive Summary

This project presents a secure, scalable, high-performance enterprise network for a regional R&D and production hub modeled for :contentReference[oaicite:0]{index=0}.

The infrastructure supports:
- 48 fixed desktop workstations
- Hybrid AI compute architecture with centralized servers
- Two-floor enterprise layout
- VLAN-based segmentation with DMZ design
- Enterprise-grade security (ACLs, firewall, AAA)
- Full scalability under a €300,000 budget constraint

The solution combines real-world enterprise architecture with Cisco Packet Tracer simulation for validation.

---

## 2. Project Objectives

- Build a secure enterprise network
- Support AI research and multimedia production workloads
- Centralize compute and storage resources
- Implement VLAN-based departmental segmentation
- Ensure high availability and redundancy
- Maintain cost efficiency within €300,000

---

## 3. Project Team

| ID | Name | Role | Responsibility |
|----|------|------|----------------|
| 101 | Umrah Javed | Project Manager | Planning, coordination, reporting |
| 102 | Lakshmi | Network Architect | Network design, IP planning |
| 65 | Joseph | Network Configurator | Switch/VLAN configuration |
| 104 | Tom | Router Configurator | Routing & WAN setup |
| 502 | Derya | Security Specialist | Firewall, ACLs, security design |
| 106 | Mohammad Sabbir | Testing Engineer | Testing & validation |

<br>

 - [Project Report](https://docs.google.com/document/d/1DMaxaz06xuGK3nqWaesTG161oZ0LNGkCMt93mNsqlTE/edit?tab=t.0)

---

## 4. Network Architecture Overview
<img width="1438" height="715" alt="Screenshot 2026-07-01 020227" src="https://github.com/user-attachments/assets/d1df663e-dfc7-4639-8115-544732e5f39a" />

### 4.1 Design Model
- Leaf–Spine architecture (data-center design)
- OSPF-based dynamic routing
- VLAN segmentation for departments and services
- Centralized compute and storage infrastructure

### 4.2 Key Components
- Spine Layer: Core routing backbone
- Leaf Layer: VLAN aggregation + SVIs
- Access Layer: Department connectivity
- Edge Layer: Internet + DMZ services
<br>

  - [Project Architect Report](https://onedrive.live.com/:w:/g/personal/2ED29B16583D7AEB/IQA_asth1PL5SKIs1TYCRVB2AdcGAy1CSZ58isERBwxb4L8?resid=2ED29B16583D7AEB!s61cb6a3ff2d448f9a22cd53602455076&ithint=file%2Cdocx&e=nhuold&migratedtospo=true&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8yZWQyOWIxNjU4M2Q3YWViL0lRQV9hc3RoMVBMNVNLSXMxVFlDUlZCMkFkY0dBeTFDU1o1OGlzRVJCd3hiNEw4P2U9bmh1b2xk)

---

## 5. Real vs Simulation Design
<img width="1024" height="1072" alt="real life" src="https://github.com/user-attachments/assets/a1a7248a-01f2-447c-ae68-ddfb0d7e6458" />


## 6. VLAN & IP Design

- 10 VLANs (Departments, Servers, DMZ, Storage, Guest)
- Uniform `/24` subnet design
- Gateway standardization at `.254`

### VLANs
- VLAN 10: IT (192.168.10.0/24)
- VLAN 20: Production (192.168.20.0/24)
- VLAN 70: Server Farm (192.168.70.0/24)
- VLAN 80: DMZ (192.168.80.0/24)
- VLAN 90: iSCSI Storage (192.168.90.0/24)
- VLAN 99: Guest Network (192.168.99.0/24)

<br>

  - [VLAN subnetting Report](https://onedrive.live.com/:w:/g/personal/2ED29B16583D7AEB/IQCOUg_S2HeRTYv8COrSqzZSAUokCXp3B6q5rFEMOABfU5o?resid=2ED29B16583D7AEB!sd20f528e77d84d918bfc08ead2ab3652&ithint=file%2Cdocx&e=TF3LAD&migratedtospo=true&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8yZWQyOWIxNjU4M2Q3YWViL0lRQ09VZ19TMkhlUlRZdjhDT3JTcXpaU0FVb2tDWHAzQjZxNXJGRU1PQUJmVTVvP2U9VEYzTEFE)
  

---

## 7. Core Services

- DHCP (centralized)
- DNS (nvidia.local)
- AAA/RADIUS authentication
- Syslog monitoring
- Web & FTP (DMZ)
- AI Compute Server (centralized workload simulation)

<br>

   - [Device Configuration](https://onedrive.live.com/:w:/g/personal/2ED29B16583D7AEB/IQDZyPOhp-U4ToqKhKAoIOdaAR5S-M0OMNFU8hwMlpYG-gk?resid=2ED29B16583D7AEB!sa1f3c8d9e5a74e388a8a84a02820e75a&ithint=file%2Cdocx&e=UzNG7i&migratedtospo=true&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8yZWQyOWIxNjU4M2Q3YWViL0lRRFp5UE9ocC1VNFRvcUtoS0FvSU9kYUFSNVMtTTBPTU5GVThod01scFlHLWdrP2U9VXpORzdp)

---

## 8. Security Architecture

A full defense-in-depth model is implemented:

### 8.1 Network Security
- ACL-based segmentation
- VLAN isolation
- DMZ separation
- Guest network restriction

### 8.2 Perimeter Security
- NAT/PAT via firewall
- DMZ exposure control
- Firewall 

### 8.3 Endpoint & Layer 2 Security
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection
- BPDU Guard / Root Guard
- SSH-only management access

<br>

  - [Security Configuration Report](https://onedrive.live.com/:w:/g/personal/2ed29b16583d7aeb/IQDGXfk3W4jZRKSdATv7Y4M8AQITYQ25q-k5yeJHMh2dqk0?rtime=qDUJ3D7X3kg&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8yZWQyOWIxNjU4M2Q3YWViL0lRREdYZmszVzRqWlJLU2RBVHY3WTRNOEFRSVRZUTI1cS1rNXllSkhNaDJkcWswP2U9a3pnYTdq)

---

## 9. Infrastructure Design

### 9.1 Spine–Leaf Benefits
- Fixed 2-hop communication model
- OSPF ECMP redundancy
- Scalable horizontal expansion
- High-performance AI workload support

### 9.2 Hardware Strategy
Enterprise-grade design based on:
- PowerEdge servers
- Cisco Catalyst switching fabric
- GPU-based compute nodes for AI workloads

<br>

 - [Network Implementation Report](https://docs.google.com/document/d/1RvWtUz611d6_-w3-KqlIeZYSyDIpQHdhrgV3UUz8WJc/edit?tab=t.0)
---

## 10. Cost Summary

### Total Budget Scenarios
<img width="1693" height="929" alt="ChatGPT Image Jul 1, 2026, 04_58_58 PM" src="https://github.com/user-attachments/assets/6071e5a7-0280-423b-b0ce-1fe08eb525f4" />

<br>

- [Cost Breakdown & Product](https://docs.google.com/document/d/1bboHU8arcX9WRqJV_SS1TALjEVk40p5xuDmmRvxyJFw/edit?tab=t.0#heading=h.cclrmpx572o1)



## 11. Insurance Coverage

Insurance is provided by:
- AG (physical infrastructure)
- Hiscox (cyber + liability)

Coverage includes:
- Hardware protection
- Cybersecurity risk (ransomware, breaches)
- GDPR compliance coverage
- Business interruption insurance

<br>

  - [Insurance Contract & Proposal](https://docs.google.com/document/d/1u8tu4gbClACnRnguTLpwwez9HzWFk7UXWXtYdZzLI1g/edit?tab=t.0#heading=h.7z77w9ivdobs) 

---

## 12. Network Testing Summary

All systems were validated:

- VLAN segmentation ✔
- Inter-VLAN routing ✔
- DHCP/DNS services ✔
- Firewall & NAT ✔
- AAA authentication ✔
- DMZ isolation ✔
- SSH secure access ✔
- Syslog monitoring ✔

<br>

 - [Project Testing Report](https://docs.google.com/document/d/18BBD_nMbb2LdoiE-7Aw_tKg9OfRnAjEfpcx4S6tRusU/edit?tab=t.0) 

---

## 13. Packet Tracer Limitations

Limitations include:
- Partial ACL enforcement inconsistencies
- No full AAA/RADIUS simulation
- No iSCSI or AI workload execution
- Limited firewall feature simulation
- No hardware StackWise support

Despite this, logical network design remains fully accurate.
<br>
 - [Limitation Report](https://onedrive.live.com/:w:/g/personal/2ED29B16583D7AEB/IQCPIBtFwEvFRbje6TJAZde4ARFKBMCmrq53YXa7Dqedey8?resid=2ED29B16583D7AEB!s451b208f4bc045c5b8dee9324065d7b8&ithint=file%2Cdocx&e=EXlqr7&migratedtospo=true&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy8yZWQyOWIxNjU4M2Q3YWViL0lRQ1BJQnRGd0V2RlJiamU2VEpBWmRlNEFSRktCTUNtcnE1M1lYYTdEcWVkZXk4P2U9RVhscXI3)
---

## 14. Conclusion

This project delivers a fully validated enterprise-grade network architecture for a regional R&D hub. It ensures:

- High security (multi-layer defense)
- High availability (spine–leaf + OSPF ECMP)
- Scalability for future AI workloads
- Cost efficiency within budget constraints

The design is suitable for real-world deployment in a modern AI-driven enterprise environment aligned with NVIDIA-scale infrastructure requirements.

---
