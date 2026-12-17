<div align="center">

# Computer Networks & Network Programming

### `25CS2208E` · 24-Skill Practical Learning Repository

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=for-the-badge)](https://github.com/tejaswin-amara/KLH_CSIT_2026-27_CNNP_S11)
[![Credits](https://img.shields.io/badge/CREDITS-3-0377ff?style=for-the-badge)](#course-at-a-glance)
[![Semester](https://img.shields.io/badge/SEMESTER-2026--27%20EVEN-8534f3?style=for-the-badge)](#course-at-a-glance)
[![Skills](https://img.shields.io/badge/PRACTICAL%20SKILLS-24-ef2aa4?style=for-the-badge)](./Skill/README.md)

<p>
  <em>Understand how data moves, measure how networks behave, build and inspect protocol implementations, and troubleshoot the path from physical media to real-time applications.</em>
</p>

[Course overview](#course-at-a-glance) ·
[Learning areas](#six-learning-areas) ·
[Course outcomes](#course-outcomes) ·
[24 practical skills](./Skill/README.md) ·
[Resources](#reference-material)

</div>

---

> [!IMPORTANT]
> **The engineering theme:** network behaviour must be explained with protocol reasoning and observable evidence—not only with a successful ping or an average throughput number.
>
> This repository organizes the course's 24 skilling sessions. Individual weekly pages distinguish material actually present in the repository from planned work and measurements that have not yet been verified.

## Course at a glance

| Detail | Course handout |
|---|---|
| Course title | Computer Networks and Network Programming |
| Course code | `25CS2208E` |
| Academic term | 2026–2027 · Even Semester |
| Credits | 3 |
| L–T–P–S structure | `2–0–0–4` |
| Prerequisite | `25MT1002E` — Discrete Mathematics |
| Skilling plan | 24 sessions |
| Repository index | [`Skill/README.md`](./Skill/README.md) |

## Six learning areas

The course is organized around six connected outcomes, from network measurement through real-time performance.

| Area | Focus | Outcome |
|---|---|:---:|
| **01 · The Network as a Measured System** | Layering, encapsulation, MTU, delay, throughput, queueing, Little’s Law, BDP, jitter, and percentiles | CO1 |
| **02 · Being the Stack** | Sockets, HTTP/1.1, DNS, I/O models, TCP state/reassembly, retransmission, congestion control, and TLS | CO2 |
| **03 · Addressing, Routing & Internetworking** | Prefix arithmetic, VLSM, IPv6, DHCP, forwarding, routing protocols, NAT, redundancy, BGP, and overlays | CO3 |
| **04 · Below the IP Address** | Ethernet, FCS/CRC, MAC learning, VLANs, STP, LACP, physical media, RF, Wi-Fi, and constrained links | CO4 |
| **05 · Running What You Built** | Formal troubleshooting, observability, availability, ACLs, firewalls, Zero Trust, rate limiting, and automation | CO5 |
| **06 · Predictability: Real-Time, Multicast & QoS** | Jitter, playout buffers, queue disciplines, DiffServ, media bandwidth, E-model, multicast, and PTP | CO6 |

## Course outcomes

| Outcome | What the learner is expected to do | BTL |
|:---:|---|:---:|
| **CO1** | Analyze a network as a measured system, accounting for encapsulation, MTU, delay components, min-cut throughput, queueing, Little’s Law, BDP, jitter, and latency percentiles using evidence. | 4 |
| **CO2** | Implement transport and application-layer components in C, including sockets, framing, HTTP/1.1, DNS, I/O models, TCP reassembly, retransmission, congestion control, and TLS; validate interoperability with a Linux TCP peer. | 6 |
| **CO3** | Apply addressing, subnetting, summarization, IPv6, DHCP relay, forwarding, routing, NAT, redundancy, BGP, and overlays to design a resilient internetwork. | 3 |
| **CO4** | Analyze Ethernet, CRC, switching, VLANs, STP, LACP, media budgets, RF, CSMA/CA, MCS, airtime, and constrained links; diagnose link-layer faults. | 4 |
| **CO5** | Evaluate and operate network infrastructure using hypothesis-driven troubleshooting, availability arithmetic, observability, access control, firewalls, Zero Trust, VPN MTU, token buckets, and automation. | 5 |
| **CO6** | Design and defend a latency and jitter budget for real-time traffic using queue disciplines, DiffServ, playout buffers, the E-model, multicast, and PTP; validate p50/p99 behaviour under contention. | 6 |

## Practical learning path

The weekly sequence follows the handout's **24 skilling sessions**. Each page links the topic to its course outcome and records the evidence available for that exercise.

```mermaid
flowchart LR
    A["Weeks 01–04<br/>Measurement<br/>CO1"] --> B["Weeks 05–12<br/>The Stack<br/>CO2"]
    B --> C["Weeks 13–16<br/>Addressing & Routing<br/>CO3"]
    C --> D["Weeks 17–20<br/>Link & Physical Layers<br/>CO4"]
    D --> E["Weeks 21–22<br/>Operations<br/>CO5"]
    E --> F["Weeks 23–24<br/>Real-Time QoS<br/>CO6"]
```

<details>
<summary><strong>Browse all 24 practical skills</strong></summary>

| Week | Skill | CO |
|:---:|---|:---:|
| [01](./Skill/Week%2001/README.md) | Encapsulation Builder | CO1 |
| [02](./Skill/Week%2002/README.md) | Three-Point Capture | CO1 |
| [03](./Skill/Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | CO1 |
| [04](./Skill/Week%2004/README.md) | Percentiles, Bandwidth-Delay Product (BDP), and Buffer Analysis | CO1 |
| [05](./Skill/Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | CO2 |
| [06](./Skill/Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | CO2 |
| [07](./Skill/Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | CO2 |
| [08](./Skill/Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | CO2 |
| [09](./Skill/Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | CO2 |
| [10](./Skill/Week%2010/README.md) | RTO Estimation and Loss Recovery | CO2 |
| [11](./Skill/Week%2011/README.md) | Slow Start, AIMD Convergence, and Buffer Sizing | CO2 |
| [12](./Skill/Week%2012/README.md) | Mathis Model and TLS | CO2 |
| [13](./Skill/Week%2013/README.md) | Prefix Explorer, Address Planning, and Route Summarization | CO3 |
| [14](./Skill/Week%2014/README.md) | DHCP Configuration and Troubleshooting | CO3 |
| [15](./Skill/Week%2015/README.md) | Longest-Prefix Matching, SPF, and Count-to-Infinity | CO3 |
| [16](./Skill/Week%2016/README.md) | Convergence Budget, NAT, and Overlay MTU | CO3 |
| [17](./Skill/Week%2017/README.md) | CRC and Broadcast-Storm Analysis | CO4 |
| [18](./Skill/Week%2018/README.md) | VLAN, Spanning Tree, LACP, and Physical Media | CO4 |
| [19](./Skill/Week%2019/README.md) | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | CO4 |
| [20](./Skill/Week%2020/README.md) | Channel Planning, Airtime Fairness, and Constrained Links | CO4 |
| [21](./Skill/Week%2021/README.md) | Availability Chain, Cardinality, and Flow Sampling | CO5 |
| [22](./Skill/Week%2022/README.md) | Filtering, Token Bucket, and Tunnel Overhead | CO5 |
| [23](./Skill/Week%2023/README.md) | Playout Buffer, E-Model, and Media Bandwidth | CO6 |
| [24](./Skill/Week%2024/README.md) | Queue Disciplines, Multicast, and PTP | CO6 |

</details>

## Project direction

The course handout frames its project-based learning around three connected efforts:

| Track | Direction |
|---|---|
| **SETU-LINK** | Design and operate a programmable campus internetwork. |
| **SETU-STACK** | Implement network protocol-stack components in C. |
| **SETU-EDGE** | Engineer predictable network performance under contention. |

These tracks provide the context for applying protocol knowledge, network programming, routing and switching, troubleshooting, automation, and performance measurement.

## Tools and technologies

The handout names the following open-source tools and platforms in its course objectives. Their inclusion here describes the course toolset; it does not imply that every tool is already configured in this repository.

| Domain | Tools / technologies |
|---|---|
| Routing and virtual switching | FRRouting, Open vSwitch |
| Network services | Kea DHCP, BIND9 |
| Automation | Ansible, Python |
| Linux networking | Network namespaces, routing and interface utilities, traffic control |
| Inspection and measurement in existing lab material | Wireshark/TShark, tcpdump, iPerf3, netcat, `tc netem`, Scapy, pytest |

## Repository guide

- **[MOOC certificates](./MOOCS/README.md)** for the three Cisco Networking Academy course records.
- **[Open the 24-skill index](./Skill/README.md)** for weekly summaries, evidence status, and links.
- Each **Week NN** folder contains its README and any available handout, script, capture, measurement, or supporting image.
- Existing READMEs report what the files actually show. A listed measurement is not treated as verified unless the submitted material supports it.

> [!WARNING]
> Network namespaces, qdiscs, routing changes, packet captures, and Layer 2 loop exercises can affect connectivity. Reproduce experiments only in an isolated lab or on infrastructure you are authorized to modify.

## Reference material

### Textbooks

1. *Computer Networking: A Top-Down Approach* — James F. Kurose and Keith W. Ross, Pearson, 8th edition (2021).
2. *TCP/IP Illustrated, Volume 1: The Protocols* — Kevin R. Fall and W. Richard Stevens, Addison-Wesley, 2nd edition (2011).
3. *Unix Network Programming, Volume 1: The Sockets Networking API* — W. Richard Stevens, Bill Fenner, and Andrew M. Rudoff, Addison-Wesley, 3rd edition (2004).
4. *Computer Networks: A Systems Approach* — Larry L. Peterson and Bruce S. Davie, Morgan Kaufmann, 6th edition (2021).
5. *High Performance Browser Networking* — Ilya Grigorik, O’Reilly Media (2013).

### Reference books

- *The Linux Programming Interface* — Michael Kerrisk, No Starch Press (2010).
- *CompTIA Network+ Study Guide: Exam N10-009* — Todd Lammle and Jon Buhagiar, Sybex/Wiley, 6th edition (2024).
- *CCNA 200-301 Official Cert Guide Library* — Wendell Odom, Cisco Press, 2nd edition (2024).

### Online resources listed in the course handout

- [NPTEL — Computer Networks](https://nptel.ac.in/courses/106105183)
- [Coursera — Computer Communications Specialization](https://www.coursera.org/specializations/computer-communications)
- [Coursera — Computer Networking](https://www.coursera.org/learn/computer-networking)
- [Cisco Networking Academy — CCNA](https://www.netacad.com/courses/ccna?courseLang=en-US)

---

<div align="center">
  <sub><strong>25CS2208E</strong> · Computer Networks and Network Programming · 2026–2027 Even Semester</sub>
</div>
