# Enterprise WAN Technologies & High Availability

**Multi-Branch Enterprise WAN Design, Configuration, Verification & Failover Simulation in GNS3**

> Network Administration Internship Program — Week 06 Assignment
> **IT-Simplera Solutions** | Network Administration Department

---

## 📋 Overview

This project designs, builds, and verifies a **15-router, 6-site enterprise WAN** for a fictional
company, *ITSimplera Solutions*, entirely inside **GNS3**. Headquarters and five branch offices
(Lahore, Karachi, Islamabad, Peshawar, Multan) are connected over authenticated point-to-point
WAN links, routed dynamically with **OSPF**, backed up with a **GRE tunnel overlay**, and secured
at the edge with **NAT/PAT** — all designed so that the loss of any single WAN link does not
disconnect a branch from Headquarters.

| | |
|---|---|
| **Author** | M Anees Zeb Khan |
| **Registration No.** | NETB01-1111 |
| **Supervisor** | Jawad Qayum — Sr. Network Administrator |
| **Program** | Network Administration Internship — IT-Simplera Solutions |
| **Tools** | GNS3 2.2.40 · Cisco IOS 3725 (Adventerprisek9-M 12.4(15)T13) · SolarWinds Solar-PuTTY |
| **Submission** | Week 06 — Enterprise WAN & High Availability |

---

## 🎯 Objectives

- [x] Design and implement a multi-branch enterprise WAN infrastructure using GNS3
- [x] Configure PPP with CHAP authentication on every WAN link
- [x] Build a GRE tunnel overlay between HQ and every branch
- [x] Run OSPF across the entire WAN for dynamic route learning
- [x] Configure NAT/PAT at the Internet edge
- [x] Implement high availability with dual paths and floating static routes
- [x] Verify connectivity, routing, tunnels, and redundancy with Cisco IOS commands
- [x] Document and resolve real configuration/hardware issues

---

## 🗺️ Topology

```
                              ISP-CLOUD ── INTERNET-SERVER
                                  │
                              HQ-EDGE ── DR-ROUTER
                                  │
                              HQ-CORE
                    ┌──────┬──────┼──────┬──────┐
               LAHORE  KARACHI  ISLAMABAD  PESHAWAR  MULTAN
                  │       │        │          │        │
              BKUP-TX  BKUP-TX  BKUP-TX    BKUP-TX  BKUP-TX
               -LHR     -KHI     -ISB        -PEW     -MUL
```

**15 Cisco routers** across **6 sites**, connected with:
- **Primary path** — dedicated PPP/CHAP serial link, HQ-CORE ↔ each branch
- **Backup path** — GRE tunnel, HQ-EDGE ↔ each branch, riding over the BKUP-TX transit network

Full topology screenshots are in [`/screenshots`](./screenshots).

---

## 🧩 Technologies Used

| Layer | Technology |
|---|---|
| WAN Encapsulation | PPP with CHAP authentication |
| Backup Overlay | GRE Tunnels |
| Routing | OSPF (single process, area-based) |
| Address Translation | NAT / PAT (overload) |
| High Availability | Dual-path OSPF failover + floating static routes |
| Management | Loopback0 interfaces as stable Router-IDs |
| Emulation | GNS3 2.2.40, Cisco 3725 IOS images |
| Console Access | SolarWinds Solar-PuTTY |

---

## 🌐 IP Addressing Plan

### Primary Point-to-Point WAN Serial Links

| Link | Subnet | HQ-CORE Intf & IP | Branch Intf & IP | Auth |
|---|---|---|---|---|
| HQ-CORE ↔ LAHORE-RTR | 10.1.1.0/30 | Se1/0 : 10.1.1.1 | Se1/0 : 10.1.1.2 | PPP CHAP |
| HQ-CORE ↔ KARACHI-RTR | 10.1.1.4/30 | Se1/1 : 10.1.1.5 | Se1/0 : 10.1.1.6 | PPP CHAP |
| HQ-CORE ↔ ISLAMABAD-RTR | 10.1.1.8/30 | Se1/2 : 10.1.1.9 | Se1/0 : 10.1.1.10 | PPP CHAP |
| HQ-CORE ↔ PESHAWAR-RTR | 10.1.1.12/30 | Se1/3 : 10.1.1.13 | Se1/0 : 10.1.1.14 | PPP CHAP |
| HQ-CORE ↔ MULTAN-RTR | 10.1.1.16/30 | Se1/4 : 10.1.1.17 | Se1/0 : 10.1.1.18 | PPP CHAP |

### Secondary GRE Tunnel Overlay

| Tunnel | Subnet | HQ-EDGE Endpoint | Branch Endpoint |
|---|---|---|---|
| Tunnel0 (HQ↔Lahore) | 172.20.0.0/30 | 172.20.0.1 | 172.20.0.2 |
| Tunnel1 (HQ↔Karachi) | 172.20.0.4/30 | 172.20.0.5 | 172.20.0.6 |
| Tunnel2 (HQ↔Islamabad) | 172.20.0.8/30 | 172.20.0.9 | 172.20.0.10 |
| Tunnel3 (HQ↔Peshawar) | 172.20.0.12/30 | 172.20.0.13 | 172.20.0.14 |
| Tunnel4 (HQ↔Multan) | 172.20.0.16/30 | 172.20.0.17 | 172.20.0.18 |

### Enterprise LAN Segments

| Site | Gateway Router | LAN Subnet | Default Gateway |
|---|---|---|---|
| Headquarters | HQ-CORE | 192.168.10.0/24 | 192.168.10.1 |
| Lahore | LAHORE-RTR | 192.168.20.0/24 | 192.168.20.1 |
| Karachi | KARACHI-RTR | 192.168.30.0/24 | 192.168.30.1 |
| Islamabad | ISLAMABAD-RTR | 192.168.40.0/24 | 192.168.40.1 |
| Peshawar | PESHAWAR-RTR | 192.168.50.0/24 | 192.168.50.1 |
| Multan | MULTAN-RTR | 192.168.60.0/24 | 192.168.60.1 |

### Loopback / OSPF Router-IDs

| Router | Loopback0 | Purpose |
|---|---|---|
| HQ-CORE | 172.30.0.1/32 | OSPF Area 0 Hub |
| HQ-EDGE | 172.30.0.2/32 | GRE Hub / NAT Outside |
| ISP-CLOUD | 172.30.0.3/32 | Carrier Backbone |
| LAHORE-RTR | 172.30.0.11/32 | Branch 1 |
| KARACHI-RTR | 172.30.0.12/32 | Branch 2 |
| ISLAMABAD-RTR | 172.30.0.13/32 | Branch 3 |
| PESHAWAR-RTR | 172.30.0.14/32 | Branch 4 |
| MULTAN-RTR | 172.30.0.15/32 | Branch 5 |

---

## 🔐 High Availability Design

Every branch has **two independent paths** back to Headquarters:

1. **Primary** — a physical PPP/CHAP serial link straight to HQ-CORE
2. **Backup** — a GRE tunnel from HQ-EDGE, riding over the branch's BKUP-TX transit router

Because both paths run OSPF, a failed primary link is automatically withdrawn from the routing
table and traffic reconverges onto the GRE tunnel path — no manual intervention required. A
floating static route is also kept in reserve beneath OSPF as a last-resort backup path.

---

## 🛠️ Verification Commands Used

```
show ip interface brief
show interfaces serial1/0
show ppp
show ip ospf neighbor
show ip route
show ip nat translations
ping <destination>
traceroute <destination>
```

---

## 🩹 Troubleshooting Log

| Issue | Root Cause | Resolution |
|---|---|---|
| NM-4T adapter could not be added to a running router | GNS3 blocks hardware/slot changes on a powered-on node | Stopped the router, added the adapter, restarted |
| Serial interfaces stuck `administratively down` | Interfaces shutdown by default until configured | Applied IP, PPP encapsulation, CHAP, then `no shutdown` |
| `Invalid input at '^' marker` | CLI typo (`ip adress`, `route ospf 200`) | Re-typed the correct command syntax |

Full details, with console screenshots, are in [`Week6_Report_M_Anees_Zeb_Khan.pdf`](./Week6_Report_M_Anees_Zeb_Khan.pdf).

---

## 📁 Repository Structure

```
.
├── README.md
├── Week6_Report_M_Anees_Zeb_Khan.pdf   # Full written report (design, configs, verification)
├── topology/
│   └── week06-enterprise-wan.gns3      # GNS3 project file
├── configs/
│   ├── hq-core.cfg
│   ├── hq-edge.cfg
│   ├── isp-cloud.cfg
│   ├── internet-server.cfg
│   ├── lahore-rtr.cfg
│   ├── karachi-rtr.cfg
│   ├── islamabad-rtr.cfg
│   ├── peshawar-rtr.cfg
│   └── multan-rtr.cfg
└── screenshots/
    ├── topology-overview.png
    ├── ppp-chap-verification/
    ├── ospf-verification/
    ├── gre-tunnel-verification/
    └── troubleshooting/
```

---

## ▶️ How to Run This Lab

1. Install [GNS3](https://www.gns3.com/) and a Cisco 3725 (or compatible) IOS image.
2. Open `topology/week06-enterprise-wan.gns3` in GNS3.
3. Start all 15 nodes from the toolbar.
4. Connect to each router via console/telnet (e.g. through Solar-PuTTY) and apply the
   configuration from the matching file in `/configs`, or restore the saved `startup-config`
   if included in the project file.
5. Verify with the commands listed above.
6. To simulate a failure, `shutdown` a primary serial interface at HQ-CORE and confirm traffic
   reroutes over the corresponding GRE tunnel via `show ip route`.

---

## 📄 License

This project is released under the [MIT License](LICENSE) for educational use.

---

## 🙋 Contact

**M Anees Zeb Khan**
Registration No: NETB01-1111
Network Administration Internship — IT-Simplera Solutions
