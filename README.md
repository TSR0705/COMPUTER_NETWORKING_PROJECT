<div align="center">

![MetroShield — Smart Disaster Management Network](assets/header.svg)

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0.1-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](packet-tracer/MetroShield_Final_Annotated.pkt)
[![Autonomous Systems](https://img.shields.io/badge/Autonomous_Systems-5_(AS65000--AS65040)-0F294D?style=for-the-badge)](#architecture-overview)
[![Devices & Links](https://img.shields.io/badge/Topology-56_Devices_%C2%B7_58_Links-2563EB?style=for-the-badge)](#device-inventory)
[![Verification](https://img.shields.io/badge/Verification-86%2F86_Checks_Passed-16A34A?style=for-the-badge)](docs/MetroShield_Test_Results.txt)

</div>

---

## About MetroShield

**MetroShield** is a multi-autonomous-system emergency response network designed to interconnect municipal and state disaster-management agencies through a resilient state carrier backbone (`21CSC302J — Computer Networks`). Built and verified in **Cisco Packet Tracer 9.0.1**, the topology models how independently administered agency networks—each running its own interior gateway protocol—exchange critical traffic over eBGP, maintain mutual-aid backup paths, and isolate private agency networks behind carrier-grade NAT.

### Key Capabilities

- **Multi-AS Interconnection**: Five autonomous systems (`AS65000`–`AS65040`) peering via **eBGP**, including a direct **SEOC ↔ Healthcare mutual-aid link** for multihomed failover.
- **Heterogeneous Interior Routing**: Multi-area **OSPF** (Areas 0, 1, 2), **EIGRP + EIGRPv6** dual-stack pilot, **RIPv2**, **RIPv1** legacy stub integration, and **single-area OSPF**.
- **Switching, VLANs & Wireless**: 802.1Q **router-on-a-stick** trunks at SEOC HQ and District EOC, plus **WPA2-PSK Wi-Fi** with **DHCP** for shelter operations.
- **WAN & Layer-2 Security**: Single-mode **fiber** uplink, **PPP-PAP**, **PPP-CHAP**, and **HDLC** serial links.
- **Carrier NAT & Services**: Static inbound NAT (public situation portal), Dynamic NAT pool (Healthcare), PAT overload (general agency outbound), internal/external **DNS**, **HTTP**, **FTP**, **SMTP/POP3**, **Telnet**, and **SSH v2**.
- **Automated Resilience**: Live link-failure tests confirm automatic reconvergence across OSPF, EIGRP (Feasible Successor), and eBGP.

---

## Logical Topology

<div align="center">
  <img src="assets/MetroShield_Topology_Overview_Colour.png" alt="MetroShield Colour-Coded Logical Topology" width="100%" />
  <br />
  <sub><em>Full colour-coded logical workspace (56 devices, 58 links). A clean monochrome version is available at <a href="assets/MetroShield_Topology_Overview.png">assets/MetroShield_Topology_Overview.png</a>.</em></sub>
</div>

---

## Architecture Overview

| Domain / AS | Organization | Address Block | Interior Routing (IGP) | External / Special Role |
| :--- | :--- | :--- | :--- | :--- |
| **AS65000** | **GovNet State Carrier** | `10.0.0.0/16` | Static + Default | eBGP Hub (`GOV-CORE`) & NAT Gateway (`GOV-IGW`: Static, Dynamic Pool, PAT) |
| **AS65010** | **State Emergency Operations Centre (SEOC)** | `10.10.0.0/16` | Multi-Area **OSPF 10** (Areas 0, 1, 2) | 802.1Q VLANs, Core Services (Web/DNS/FTP/Mail), eBGP to `AS65000` & `AS65020` |
| **AS65020** | **Healthcare Consortium** | `10.20.0.0/16`<br>`2001:db8:20::/48` | **EIGRP 100** + **EIGRPv6** | Dual-homed spoke (`HLT-PHC`) with Feasible Successor, eBGP to `AS65000` & `AS65010` |
| **AS65030** | **Municipal Corporation (ICCC & Shelters)** | `10.30.0.0/16` | **RIPv2** (`no auto-summary`) | WPA2-PSK Wi-Fi + DHCP (`MS-SHELTER`), PPP-PAP to carrier, PPP-CHAP to Legacy |
| **AS65040** | **City Police** | `10.40.0.0/16` | Single-Area **OSPF 40** (Area 0) | Control Room & Station LANs, eBGP to `AS65000` |
| **Legacy Stub** | **Legacy Coastal Outpost** | `192.168.50.0/24` (FLSM `/27`) | **RIPv1** (Classful) | Static stub attached to `MUN-ZONE`; includes `LEG-HUB` single-collision-domain demo |
| **Simulated Internet** | **External Public Network** | `192.0.2.0/24`, `198.51.100.0/30`, `203.0.113.0/24` | Static Only (`RFC 5737`) | External HTTP (`SRV-INET-WEB`) & DNS (`SRV-INET-DNS`) test endpoints |

---

## Device Inventory

Built inside **Cisco Packet Tracer 9.0.1.0858** with **56 logical devices** and **58 connections** (57 wired links + 1 wireless association):

| Category | Model / Component | Quantity | Notes |
| :--- | :--- | :---: | :--- |
| **Routers** | Cisco 2911 | 7 | `GOV-CORE`, `EOC-BR`, `EOC-ABR1`, `EOC-ABR2`, `EOC-FIRE`, `HLT-BR`, `POL-BR` |
| **Routers** | Cisco 1941 | 9 | `GOV-IGW`, `INET-R`, `HLT-HOSP`, `HLT-PHC`, `MUN-BR`, `MUN-ZONE`, `POL-STN`, `LEG-R1`, `LEG-R2` |
| **Switches** | Cisco 2960-24TT | 12 | Access & trunk distribution switches across all agencies |
| **Hubs & Wireless** | Hub-PT & AccessPoint-PT | 2 | `LEG-HUB` (collision domain demo) & `AP-SHELTER` (`MS-SHELTER` WPA2-PSK) |
| **Endpoints** | PC-PT & Laptop-PT | 20 | 19 wired PCs + 1 wireless `LAPTOP-SHELTER` (`WPC300N` module) |
| **Servers** | Server-PT | 6 | SEOC Web, DNS, FTP, Mail + Simulated Internet Web & DNS |
| **WAN Modules** | HWIC-2T, HWIC-1GE-SFP, GLC-LH-SMD | 13 | 9× Serial 2-port cards, 2× SFP modules, 2× single-mode fiber transceivers |

---

## Verification Summary

All tests were executed directly against the saved and reopened `MetroShield_Final_Annotated.pkt` file inside Cisco Packet Tracer 9.0.1 (**86 checks passed, 0 failed**). Full raw device outputs are archived in [`docs/MetroShield_Test_Results.txt`](docs/MetroShield_Test_Results.txt).

| Test Suite | Scope | Passed | Failed |
| :--- | :--- | :---: | :---: |
| **Part 1 — Protocol Verification** | OSPF neighbors/LSDB, EIGRP/EIGRPv6 topology, eBGP sessions, 802.1Q trunks, Serial DCE/DTE | 40 | 0 |
| **Part 2 — Connectivity, NAT & CLI** | Intra/inter-VLAN, OSPF inter-area, cross-AS eBGP, IPv6 pilot, Static/Dynamic/PAT NAT, DNS, FTP, Telnet, SSH v2 | 35 | 0 |
| **Part 2b — GUI Applications** | Browser HTTP via static NAT & DNS (`portal.metroshield.example`), SMTP & POP3 mail delivery | 4 | 0 |
| **Part 3 — Failover & Recovery** | OSPF Area 0 link failure, EIGRP primary link failure, eBGP carrier fiber failure (all restored) | 7 | 0 |
| **Total** | **Complete End-to-End Lab Verification** | **86** | **0** |

> [!NOTE]
> Three Packet Tracer 9.0.1-specific behaviors (`transport input all` syntax, OSPF `area range` persistence defect on reload, and wireless client profile persistence) plus unsupported PT theory-only topics (iBGP, BGP prefix-lists, multicast PIM, Token Ring, DNS MX records) are documented in [`docs/MetroShield_Build_Notes.txt`](docs/MetroShield_Build_Notes.txt).

---

## Repository Structure

```text
COMPUTER_NETWORKING_PROJECT/
├── README.md                                        # Project overview & documentation index
├── .gitignore                                       # Excludes OS, editor, backup, and raw build log artifacts
├── assets/
│   ├── header.svg                                   # Project hero banner artwork
│   ├── MetroShield_Topology_Overview_Colour.png     # Colour-coded logical topology diagram
│   └── MetroShield_Topology_Overview.png            # Monochrome logical topology diagram
├── packet-tracer/
│   └── MetroShield_Final_Annotated.pkt              # Main Cisco Packet Tracer 9.0.1 project file
├── configs/
│   └── MetroShield_Device_Config_Backup.txt         # Running configurations of all 28 routers & switches
└── docs/
    ├── README.md                                    # Repository Git branching governance placeholder
    ├── MetroShield_Build_Notes.txt                  # Build notes, inventory, PT deviations & limitations
    ├── MetroShield_Test_Results.txt                 # Complete 86-check test log & raw IOS/PC outputs
    ├── MetroShield_Case_Study_Report.docx           # Comprehensive project case study report
    └── MetroShield_Case_Study_Presentation.pptx     # 29-slide project presentation deck
```

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/TSR0705/COMPUTER_NETWORKING_PROJECT.git
   cd COMPUTER_NETWORKING_PROJECT
   ```
2. **Open the simulation:**
   - Install **Cisco Packet Tracer 9.0.1** (or compatible newer version).
   - Open [`packet-tracer/MetroShield_Final_Annotated.pkt`](packet-tracer/MetroShield_Final_Annotated.pkt).
   - Allow ~45 seconds after opening for OSPF, EIGRP, and eBGP sessions to converge.
3. **Explore configurations & evidence:**
   - Inspect device configs in [`configs/MetroShield_Device_Config_Backup.txt`](configs/MetroShield_Device_Config_Backup.txt).
   - Review build notes and viva tips in [`docs/MetroShield_Build_Notes.txt`](docs/MetroShield_Build_Notes.txt).
   - Read the full case study in [`docs/MetroShield_Case_Study_Report.docx`](docs/MetroShield_Case_Study_Report.docx) or [`docs/MetroShield_Case_Study_Presentation.pptx`](docs/MetroShield_Case_Study_Presentation.pptx).
