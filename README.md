<div align="center">

# Computer Networks & Network Programming

### `25CS2208E` · 24 practical sessions · 6 course outcomes

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=for-the-badge)](./README.md)
[![Credits](https://img.shields.io/badge/CREDITS-3-0377ff?style=for-the-badge)](#course-at-a-glance)
[![Academic term](https://img.shields.io/badge/TERM-2026--27%20EVEN-8534f3?style=for-the-badge)](#course-at-a-glance)
[![Practical sessions](https://img.shields.io/badge/PRACTICAL%20SESSIONS-24-ef2aa4?style=for-the-badge)](./Skill/README.md)

<p>
  <img src="./assets/readme/course-system.svg" width="100%" alt="Course roadmap connecting measurement, protocol implementation, routing, link layers, network operations, and real-time quality of service." />
</p>

<em>Understand how data moves. Measure how networks behave. Build, operate, and validate the systems that carry it.</em>

[Course structure](#course-at-a-glance) ·
[Six learning areas](#six-learning-areas) ·
[24 practical skills](#24-session-lab-map) ·
[MOOC certificates](./MOOCS/README.md) ·
[Reference material](#reference-material)

</div>

---

<table width="100%">
  <tr>
    <td align="center" width="25%"><strong>24</strong><br/>Practical skill sessions</td>
    <td align="center" width="25%"><strong>6</strong><br/>Course outcomes</td>
    <td align="center" width="25%"><strong>10</strong><br/>Weeks with uploaded lab material</td>
    <td align="center" width="25%"><strong>3</strong><br/>MOOC certificate PDFs</td>
  </tr>
</table>

> [!IMPORTANT]
> **Engineering principle:** network behaviour must be explained with protocol reasoning and observable evidence—not only with a successful ping or an average throughput number.
>
> The weekly documentation separates submitted material, incomplete validation, and syllabus-based preparation. A README scaffold is not evidence that a lab has been performed.

## Course at a glance

| Detail | Course handout |
|---|---|
| Course | Computer Networks and Network Programming |
| Course code | `25CS2208E` |
| Academic term | 2026–2027 · Even Semester |
| Credits | 3 |
| L–T–P–S | `2–0–0–4` |
| Prerequisite | `25MT1002E` — Discrete Mathematics |
| Practical structure | 24 skilling sessions |
| Main lab index | [`Skill/README.md`](./Skill/README.md) |
| MOOC archive | [`MOOCS/README.md`](./MOOCS/README.md) |

## Six learning areas

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <h3>01 · Measure</h3>
      <strong>CO1 · Weeks 01–04</strong>
      <p>Layering, encapsulation, MTU, delay, min-cut throughput, queueing, Little’s Law, BDP, jitter, and latency percentiles.</p>
      <a href="./Skill/Week%2001/README.md">Start with encapsulation →</a>
    </td>
    <td width="33%" valign="top">
      <h3>02 · Build</h3>
      <strong>CO2 · Weeks 05–12</strong>
      <p>Sockets, HTTP/1.1, DNS, I/O models, TCP state and reassembly, retransmission, congestion control, and TLS.</p>
      <a href="./Skill/Week%2005/README.md">Explore the protocol stack →</a>
    </td>
    <td width="33%" valign="top">
      <h3>03 · Route</h3>
      <strong>CO3 · Weeks 13–16</strong>
      <p>Prefix arithmetic, VLSM, IPv6, DHCP, forwarding, routing protocols, NAT, redundancy, and overlay MTU.</p>
      <a href="./Skill/Week%2013/README.md">Explore addressing →</a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>04 · Connect</h3>
      <strong>CO4 · Weeks 17–20</strong>
      <p>Ethernet, FCS/CRC, MAC learning, VLANs, STP, LACP, physical media, RF, Wi-Fi, and airtime fairness.</p>
      <a href="./Skill/Week%2017/README.md">Explore link layers →</a>
    </td>
    <td width="33%" valign="top">
      <h3>05 · Operate</h3>
      <strong>CO5 · Weeks 21–22</strong>
      <p>Hypothesis-driven troubleshooting, availability, observability, ACLs, firewalls, rate limiting, tunnels, and automation.</p>
      <a href="./Skill/Week%2021/README.md">Explore network operations →</a>
    </td>
    <td width="33%" valign="top">
      <h3>06 · Predict</h3>
      <strong>CO6 · Weeks 23–24</strong>
      <p>Jitter, playout buffers, queue disciplines, DiffServ, media bandwidth, E-model, multicast, and PTP.</p>
      <a href="./Skill/Week%2023/README.md">Explore real-time networking →</a>
    </td>
  </tr>
</table>

## Course outcomes

| Outcome | Expected capability | Bloom’s level |
|:---:|---|:---:|
| **CO1** | Analyze a network as a measured system, accounting for encapsulation, MTU, delay components, min-cut throughput, queueing, Little’s Law, BDP, jitter, and latency percentiles using evidence. | BTL 4 |
| **CO2** | Create transport and application-layer components in C—sockets, framing, HTTP/1.1, DNS, I/O models, TCP reassembly, retransmission, congestion control, and TLS—and validate interoperability with a Linux TCP peer. | BTL 6 |
| **CO3** | Apply addressing, subnetting, summarization, IPv6, DHCP relay, forwarding, routing, NAT, redundancy, BGP, and overlays to design a resilient internetwork. | BTL 3 |
| **CO4** | Analyze Ethernet, CRC, switching, VLANs, STP, LACP, media budgets, RF, CSMA/CA, MCS, airtime, and constrained links; diagnose link-layer faults. | BTL 4 |
| **CO5** | Evaluate and operate network infrastructure using hypothesis-driven troubleshooting, availability arithmetic, observability, access control, firewalls, Zero Trust, VPN MTU, token buckets, and automation. | BTL 5 |
| **CO6** | Create and defend a latency/jitter budget for real-time traffic using queue disciplines, DiffServ, playout buffers, E-model, multicast, and PTP; validate p50/p99 behaviour under contention. | BTL 6 |

## 24-session lab map

The sequence moves from packet-level measurement to protocol implementation, internetwork design, link-layer engineering, operations, and real-time validation.

```mermaid
flowchart LR
    A["01–04<br/>MEASURE<br/>CO1"] --> B["05–12<br/>THE STACK<br/>CO2"]
    B --> C["13–16<br/>ROUTING<br/>CO3"]
    C --> D["17–20<br/>LINK LAYERS<br/>CO4"]
    D --> E["21–22<br/>OPERATIONS<br/>CO5"]
    E --> F["23–24<br/>REAL TIME<br/>CO6"]
```

| Week | Practical skill | CO | Focus |
|:---:|---|:---:|---|
| [01](./Skill/Week%2001/README.md) | Encapsulation Builder | CO1 | Protocol headers and wire overhead |
| [02](./Skill/Week%2002/README.md) | Three-Point Capture | CO1 | Packet flow across a routed path |
| [03](./Skill/Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | CO1 | Bottlenecks, queues, and delay |
| [04](./Skill/Week%2004/README.md) | Percentiles, BDP, and Buffer Analysis | CO1 | Throughput, RTT distribution, and BDP |
| [05](./Skill/Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | CO2 | TCP sockets and application framing |
| [06](./Skill/Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | CO2 | DNS caching, TTL, and request timing |
| [07](./Skill/Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | CO2 | fork, threads, select, and epoll |
| [08](./Skill/Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | CO2 | Event loops and bounded queues |
| [09](./Skill/Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | CO2 | TCP lifecycle and byte-stream reconstruction |
| [10](./Skill/Week%2010/README.md) | RTO Estimation and Loss Recovery | CO2 | RTT estimation and retransmission |
| [11](./Skill/Week%2011/README.md) | Slow Start, AIMD Convergence, and Buffer Sizing | CO2 | Congestion-window behaviour |
| [12](./Skill/Week%2012/README.md) | Mathis Model and TLS | CO2 | Throughput prediction and transport security |
| [13](./Skill/Week%2013/README.md) | Prefix Explorer, Address Planning, and Route Summarization | CO3 | VLSM and scalable address allocation |
| [14](./Skill/Week%2014/README.md) | DHCP Configuration and Troubleshooting | CO3 | Lease acquisition and fault diagnosis |
| [15](./Skill/Week%2015/README.md) | Longest-Prefix Matching, SPF, and Count-to-Infinity | CO3 | Forwarding and routing algorithms |
| [16](./Skill/Week%2016/README.md) | Convergence Budget, NAT, and Overlay MTU | CO3 | Failover, translation, and encapsulation |
| [17](./Skill/Week%2017/README.md) | CRC and Broadcast-Storm Analysis | CO4 | Error detection and Layer 2 loops |
| [18](./Skill/Week%2018/README.md) | VLAN, Spanning Tree, LACP, and Physical Media | CO4 | Switching fabrics and physical links |
| [19](./Skill/Week%2019/README.md) | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | CO4 | Wireless signal and airtime |
| [20](./Skill/Week%2020/README.md) | Channel Planning, Airtime Fairness, and Constrained Links | CO4 | Wireless channel design |
| [21](./Skill/Week%2021/README.md) | Availability Chain, Cardinality, and Flow Sampling | CO5 | Observability and reliability |
| [22](./Skill/Week%2022/README.md) | Filtering, Token Bucket, and Tunnel Overhead | CO5 | Policy, shaping, and tunnel cost |
| [23](./Skill/Week%2023/README.md) | Playout Buffer, E-Model, and Media Bandwidth | CO6 | Real-time media quality |
| [24](./Skill/Week%2024/README.md) | Queue Disciplines, Multicast, and PTP | CO6 | QoS, multicast, and synchronization |

## Project-based learning direction

The course handout frames its project work around three connected engineering tracks:

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <strong>SETU-LINK</strong>
      <p>Design and operate a programmable campus internetwork.</p>
      <sub>Addressing · routing · switching · operations</sub>
    </td>
    <td width="33%" valign="top">
      <strong>SETU-STACK</strong>
      <p>Implement network protocol-stack components in C.</p>
      <sub>Sockets · TCP · HTTP · DNS · concurrency</sub>
    </td>
    <td width="33%" valign="top">
      <strong>SETU-EDGE</strong>
      <p>Engineer predictable network performance under contention.</p>
      <sub>Measurement · QoS · latency · real-time</sub>
    </td>
  </tr>
</table>

## Tools and technologies

The course handout names the following open-source tools and platforms. Their inclusion describes the course toolset; it does not imply that every tool is already configured in this repository.

| Domain | Tools / technologies |
|---|---|
| Routing and virtual switching | FRRouting, Open vSwitch |
| Network services | Kea DHCP, BIND9 |
| Automation | Ansible, Python |
| Linux networking | Network namespaces, veth, iproute2, traffic control |
| Inspection and measurement in the submitted labs | Wireshark/TShark, tcpdump, iPerf3, netcat, `tc netem`, Scapy, pytest, C sockets, epoll |

## Repository navigation

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="./Skill/README.md">Practical skills</a></h3>
      <p>Weekly objectives, technical diagrams, supporting files, recorded observations, reproduction notes, and evidence status for all 24 sessions.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="./MOOCS/README.md">MOOC certificates</a></h3>
      <p>Three Cisco Networking Academy course certificate PDFs, organized as a learning pathway.</p>
    </td>
  </tr>
</table>

> [!WARNING]
> Network namespaces, qdiscs, routing changes, packet captures, and Layer 2 loop exercises can affect connectivity. Reproduce experiments only in an isolated lab or on infrastructure you are authorized to modify.

## Reference material

### Textbooks

| Title | Authors | Edition |
|---|---|---|
| *Computer Networking: A Top-Down Approach* | James F. Kurose and Keith W. Ross | 8th · 2021 |
| *TCP/IP Illustrated, Volume 1: The Protocols* | Kevin R. Fall and W. Richard Stevens | 2nd · 2011 |
| *Unix Network Programming, Volume 1: The Sockets Networking API* | W. Richard Stevens, Bill Fenner, and Andrew M. Rudoff | 3rd · 2004 |
| *Computer Networks: A Systems Approach* | Larry L. Peterson and Bruce S. Davie | 6th · 2021 |
| *High Performance Browser Networking* | Ilya Grigorik | 2013 |
| *The Linux Programming Interface* | Michael Kerrisk | 2010 |
| *CompTIA Network+ Study Guide: Exam N10-009* | Todd Lammle and Jon Buhagiar | 6th · 2024 |
| *CCNA 200-301 Official Cert Guide Library* | Wendell Odom | 2nd · 2024 |

### Online resources listed in the course handout

- [NPTEL — Computer Networks](https://nptel.ac.in/courses/106105183)
- [Coursera — Computer Communications Specialization](https://www.coursera.org/specializations/computer-communications)
- [Coursera — Computer Networking](https://www.coursera.org/learn/computer-networking)
- [Cisco Networking Academy — CCNA](https://www.netacad.com/courses/ccna?courseLang=en-US)

---

<div align="center">
  <sub><strong>25CS2208E</strong> · Computer Networks and Network Programming · 2026–2027 Even Semester</sub>
</div>
