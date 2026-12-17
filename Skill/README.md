<div align="center">

# Practical Skills

### Computer Networks & Network Programming · `25CS2208E`

[![Sessions](https://img.shields.io/badge/SESSIONS-24-08872b?style=for-the-badge)](#24-session-directory)
[![Outcomes](https://img.shields.io/badge/COURSE%20OUTCOMES-6-0377ff?style=for-the-badge)](#six-learning-areas)
[![Evidence](https://img.shields.io/badge/WEEKS%20WITH%20MATERIAL-01--10-8534f3?style=for-the-badge)](#evidence-and-validation-status)

<p>
  <img src="../assets/readme/skill-landscape.svg" width="100%" alt="Six-stage course map grouping all 24 practical skill sessions into measurement, protocol stack, routing, link layers, operations, and real-time networking." />
</p>

[24-session directory](#24-session-directory) ·
[Evidence status](#evidence-and-validation-status) ·
[Lab safety](#working-with-the-lab-material)

</div>

---

> [!NOTE]
> This index follows the course handout’s 24-session Skilling Course Delivery Plan. Weeks 01–10 contain submitted files; Weeks 11–24 contain syllabus-based README scaffolds. The status shown for each week describes the repository contents, not an academic grade.

## Six learning areas

<table width="100%">
  <tr>
    <td width="33%" valign="top"><strong>CO1 · MEASURE</strong><br/><sub>Weeks 01–04</sub><p>Encapsulation, packet captures, queueing, Little’s Law, BDP, and latency percentiles.</p></td>
    <td width="33%" valign="top"><strong>CO2 · THE STACK</strong><br/><sub>Weeks 05–12</sub><p>Sockets, application framing, DNS, I/O models, TCP, congestion control, and TLS.</p></td>
    <td width="33%" valign="top"><strong>CO3 · ROUTE</strong><br/><sub>Weeks 13–16</sub><p>Address planning, DHCP, forwarding, routing convergence, NAT, and overlay MTU.</p></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><strong>CO4 · LINK LAYERS</strong><br/><sub>Weeks 17–20</sub><p>CRC, switching, VLANs, STP, LACP, RF link budgets, and airtime.</p></td>
    <td width="33%" valign="top"><strong>CO5 · OPERATE</strong><br/><sub>Weeks 21–22</sub><p>Availability, observability, flow sampling, policy filtering, and rate limiting.</p></td>
    <td width="33%" valign="top"><strong>CO6 · REAL TIME</strong><br/><sub>Weeks 23–24</sub><p>Media buffers, E-model, queue disciplines, multicast, and PTP.</p></td>
  </tr>
</table>

## 24-session directory

| Week | Skill | CO | Focus | Repository state |
|:---:|---|:---:|---|---|
| [01](./Week%2001/README.md) | Encapsulation Builder | CO1 | Protocol headers and wire overhead | 3 artifacts · capture evidence |
| [02](./Week%2002/README.md) | Three-Point Capture | CO1 | Packet flow across a routed path | 4 artifacts · 3 captures |
| [03](./Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | CO1 | Bottlenecks, queues, and delay | 5 artifacts · partial validation |
| [04](./Week%2004/README.md) | Percentiles, BDP, and Buffer Analysis | CO1 | Throughput, RTT distribution, and BDP | 1 handout · measurements |
| [05](./Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | CO2 | TCP sockets and application framing | 1 handout · DNS material also present |
| [06](./Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | CO2 | DNS caching, TTL, and request timing | 1 handout · content cross-labelled |
| [07](./Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | CO2 | fork, threads, select, and epoll | 9 artifacts · logs and CSVs |
| [08](./Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | CO2 | Event loops and bounded queues | 1 handout · validation incomplete |
| [09](./Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | CO2 | TCP lifecycle and byte-stream reconstruction | 1 handout · validation incomplete |
| [10](./Week%2010/README.md) | RTO Estimation and Loss Recovery | CO2 | RTT estimation and retransmission | 1 handout · validation incomplete |
| [11](./Week%2011/README.md) | Slow Start, AIMD Convergence, and Buffer Sizing | CO2 | Congestion-window behaviour | README scaffold |
| [12](./Week%2012/README.md) | Mathis Model and TLS | CO2 | Throughput prediction and transport security | README scaffold |
| [13](./Week%2013/README.md) | Prefix Explorer, Address Planning, and Route Summarization | CO3 | VLSM and scalable address allocation | README scaffold |
| [14](./Week%2014/README.md) | DHCP Configuration and Troubleshooting | CO3 | Lease acquisition and fault diagnosis | README scaffold |
| [15](./Week%2015/README.md) | Longest-Prefix Matching, SPF, and Count-to-Infinity | CO3 | Forwarding and routing algorithms | README scaffold |
| [16](./Week%2016/README.md) | Convergence Budget, NAT, and Overlay MTU | CO3 | Failover, translation, and encapsulation | README scaffold |
| [17](./Week%2017/README.md) | CRC and Broadcast-Storm Analysis | CO4 | Error detection and Layer 2 loops | README scaffold |
| [18](./Week%2018/README.md) | VLAN, Spanning Tree, LACP, and Physical Media | CO4 | Switching fabrics and physical links | README scaffold |
| [19](./Week%2019/README.md) | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | CO4 | Wireless signal and airtime | README scaffold |
| [20](./Week%2020/README.md) | Channel Planning, Airtime Fairness, and Constrained Links | CO4 | Wireless channel design | README scaffold |
| [21](./Week%2021/README.md) | Availability Chain, Cardinality, and Flow Sampling | CO5 | Observability and reliability | README scaffold |
| [22](./Week%2022/README.md) | Filtering, Token Bucket, and Tunnel Overhead | CO5 | Policy, shaping, and tunnel cost | README scaffold |
| [23](./Week%2023/README.md) | Playout Buffer, E-Model, and Media Bandwidth | CO6 | Real-time media quality | README scaffold |
| [24](./Week%2024/README.md) | Queue Disciplines, Multicast, and PTP | CO6 | QoS, multicast, and synchronization | README scaffold |

## Evidence and validation status

| Status | What it means |
|---|---|
| **Files present** | The directory contains one or more handouts, captures, scripts, logs, measurements, or images. This does not mean every experiment passed. |
| **Validation incomplete** | The handout includes implementation or test attempts, but the available evidence does not establish a successful end-to-end run. |
| **README scaffold** | The page documents the official objective and suggested evidence. No lab result is claimed. |

### Important evidence notes

- **Week 03:** The handout reports a 5 Mbit/s bottleneck experiment. The 16/64/256 KB buffer sweep and numerical Little’s Law validation are explicitly unverified.
- **Week 04:** Throughput and latency percentiles are recorded, but the handout does not supply one definitive numerical BDP result.
- **Weeks 05–06:** The files appear cross-labelled against the syllabus. Week 05 contains socket-backlog and DNS/web-load work; the one-page Week 06 PDF contains HTTP framing output. The original files remain in their current folders.
- **Week 07:** Three-run logs and CSVs support the comparison. The README reports results across memory, CPU, throughput, and p99 latency rather than declaring one universal winner.
- **Weeks 08–10:** The handouts show implementation fragments and diagnostic attempts, with missing executables, command errors, or missing capture files. These are not presented as completed validation.
- **Weeks 11–24:** These are preparation scaffolds. Add the instructor handout, source/configuration, captures, output, and measurements when those artifacts are available.

## Working with the lab material

The submitted exercises use Ubuntu/WSL2 and Linux networking tools such as network namespaces, veth pairs, `iproute2`, `tc netem`, TBF, iPerf3, netcat, tcpdump, TShark/Wireshark, Python, Scapy, pytest, C sockets, and epoll. The course objectives also name FRRouting, Open vSwitch, Kea, BIND9, and Ansible.

> [!WARNING]
> Run experiments in an isolated lab. Review scripts before execution, check for existing namespaces and qdiscs, and do not create Layer 2 loops or generate disruptive traffic on production, campus, or shared networks.

---

<div align="center">
  <sub><a href="../README.md">Course overview</a> · <a href="../MOOCS/README.md">MOOC certificates</a> · <strong>25CS2208E</strong></sub>
</div>
