# 🧾 README — WLAN VRRP HSB Network Topology (Huawei eNSP)

## 📘 Overview
This project simulates a **Huawei-based WLAN network** using **Virtual Router Redundancy Protocol (VRRP)** and **Hot Standby (HSB)** architecture. The topology was designed and tested in **Huawei eNSP**, providing redundancy, wireless access, and dynamic routing capabilities.

The simulation demonstrates:
- High availability using VRRP between dual Access Controllers (ACs)
- Wireless LAN deployment using Huawei Access Points (APs)
- Layer 2 switching and interconnectivity through S5700 switches
- Layer 3 routing with a core Huawei router
- STA (station) devices simulating client connectivity

---

## 🧩 Devices Included

| Device Name | Model | MAC Address | Interfaces |
|--------------|--------|--------------|-------------|
| AP1 | Huawei AP4050 | 00-E0-FC-8F-52-10 | Ethernet x2 (GE) |
| AP2 | Huawei AP4050 | 00-E0-FC-06-5F-00 | Ethernet x2 (GE) |
| AC1 | Huawei AC6005 | 00-E0-FC-08-72-36 | Ethernet x8 (GE) |
| AC2 | Huawei AC6005 | 00-E0-FC-9A-29-A9 | Ethernet x8 (GE) |
| S1 | Huawei S5700 | 4C-1F-CC-D0-36-69 | Ethernet x24 (GE) |
| S2 | Huawei S5700 | 4C-1F-CC-7F-38-C6 | Ethernet x24 (GE) |
| R1 | Huawei Router | 54-89-98-F2-72-86 | Ethernet x6 (GE), Serial x4 |
| STA1 | Station (Client) | 54-89-98-C4-29-6D | — |
| STA2 | Station (Client) | 54-89-98-0C-11-01 | — |

---

## 🔧 Network Design Features
- **Core Layer:** Huawei Router (R1) managing Layer 3 connectivity and VRRP gateway communication.
- **Distribution Layer:** Dual Huawei S5700 switches providing redundancy and VLAN segmentation.
- **Access Layer:** Two Huawei AC6005 controllers configured in **VRRP active-standby** mode.
- **Wireless Layer:** Huawei AP4050s managed centrally by ACs, broadcasting WLAN SSIDs to STA clients.
- **Clients:** Simulated STA endpoints for wireless connectivity and failover testing.

---

## 🧠 Key Protocols and Configurations
- **VRRP:** Provides virtual IP-based gateway redundancy between AC1 and AC2.
- **HSB (Hot Standby Backup):** Ensures AC2 automatically takes over in case AC1 fails.
- **WLAN Configuration:** SSIDs, VLAN mapping, and CAPWAP tunnel setup between APs and ACs.
- **VLANs:** Segmented to separate management, user, and control traffic.
- **IP Schema:** (Customize this section with your addressing plan if needed)

---

## ⚙️ Simulation Requirements
- **Software:** Huawei eNSP (Enterprise Network Simulation Platform)
- **Version:** eNSP v1.3 or later
- **Memory:** ≥ 8 GB RAM recommended
- **Modules Required:** Router, Switch (S5700), AC, AP, STA

---

## 🧩 Suggested Use Cases
- Study and demonstration of **VRRP configuration** and **failover testing**
- WLAN planning and **AP-AC binding**
- **Layer 2/Layer 3** Huawei networking concepts
- Redundancy validation and fault tolerance simulation

---

## 🗂️ File Information
- **File Name:** `WLAN-VRRP-HSB.topo`  
- **File Type:** Huawei eNSP Topology XML  
- **Encoding:** UNICODE (Huawei default)
