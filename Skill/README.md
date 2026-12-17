<div align="center">

# Practical Skills

### Computer Networks & Network Programming · `25CS2208E`

[![Skills](https://img.shields.io/badge/SKILL_SESSIONS-24-08872b?style=for-the-badge)](#weekly-skill-map)
[![Weeks with material](https://img.shields.io/badge/WEEKS_01--10-MATERIAL%20AVAILABLE-0377ff?style=for-the-badge)](#evidence-status)
[![Weeks 11–24](https://img.shields.io/badge/WEEKS_11--24-SCAFFOLDS-8534f3?style=for-the-badge)](#evidence-status)

<p><em>A navigable record of the course's 24 skilling sessions, with supporting files and evidence status kept explicit.</em></p>

[Weekly skill map](#weekly-skill-map) · [Evidence status](#evidence-status) · [Reproduction notes](#working-with-the-lab-material)

</div>

---

> [!NOTE]
> The weekly sequence and course-outcome mapping follow the course handout's Skilling Course Delivery Plan. Weeks 01–10 contain submitted material. Weeks 11–24 currently contain README scaffolds based on the listed session objectives; their lab artifacts and results are pending.

## Weekly skill map

| Week | Skill | Course outcome | Repository contents |
|:---:|---|:---:|---|
| [01](./Week%2001/README.md) | Encapsulation Builder | CO1 | PDFs and PCAPNG |
| [02](./Week%2002/README.md) | Three-Point Capture | CO1 | PDF and three PCAP captures |
| [03](./Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | CO1 | PDF, shell script, captures, graph |
| [04](./Week%2004/README.md) | Percentiles, Bandwidth-Delay Product, and Buffer Analysis | CO1 | PDF and recorded measurements |
| [05](./Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | CO2 | PDF with socket/backlog and DNS/web-load material |
| [06](./Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | CO2 | One-page PDF currently shows HTTP framing output |
| [07](./Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | CO2 | PDF, three run logs, CSVs, averages, image |
| [08](./Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | CO2 | PDF; successful server execution is not evidenced |
| [09](./Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | CO2 | PDF; implementation tests/capture are not present |
| [10](./Week%2010/README.md) | RTO Estimation and Loss Recovery | CO2 | PDF; expected capture was not created |
| [11](./Week%2011/README.md) | Slow Start, AIMD Convergence, and Buffer Sizing | CO2 | README scaffold |
| [12](./Week%2012/README.md) | Mathis Model and TLS | CO2 | README scaffold |
| [13](./Week%2013/README.md) | Prefix Explorer, Address Planning, and Route Summarization | CO3 | README scaffold |
| [14](./Week%2014/README.md) | DHCP Configuration and Troubleshooting | CO3 | README scaffold |
| [15](./Week%2015/README.md) | Longest-Prefix Matching, SPF, and Count-to-Infinity | CO3 | README scaffold |
| [16](./Week%2016/README.md) | Convergence Budget, NAT, and Overlay MTU | CO3 | README scaffold |
| [17](./Week%2017/README.md) | CRC and Broadcast-Storm Analysis | CO4 | README scaffold |
| [18](./Week%2018/README.md) | VLAN, Spanning Tree, LACP, and Physical Media | CO4 | README scaffold |
| [19](./Week%2019/README.md) | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | CO4 | README scaffold |
| [20](./Week%2020/README.md) | Channel Planning, Airtime Fairness, and Constrained Links | CO4 | README scaffold |
| [21](./Week%2021/README.md) | Availability Chain, Cardinality, and Flow Sampling | CO5 | README scaffold |
| [22](./Week%2022/README.md) | Filtering, Token Bucket, and Tunnel Overhead | CO5 | README scaffold |
| [23](./Week%2023/README.md) | Playout Buffer, E-Model, and Media Bandwidth | CO6 | README scaffold |
| [24](./Week%2024/README.md) | Queue Disciplines, Multicast, and PTP | CO6 | README scaffold |

## Evidence status

| State | Meaning |
|---|---|
| **Material present** | One or more handouts, captures, scripts, logs, measurements, or images are stored in the week folder. This does not automatically mean every experiment passed. |
| **Validation incomplete** | The handout contains implementation or test attempts, but the available transcript does not establish a successful end-to-end run. |
| **Scaffold** | The README documents the official objective and an evidence plan; no lab result is claimed. |

### Notes that affect interpretation

- **Week 03:** The handout reports a 5 Mbit/s bottleneck experiment. It also states that the 16/64/256 KB buffer sweep and the backlog/loaded-waiting-time/average-queue measurements for Little’s Law are not verified.
- **Week 04:** Throughput and latency-percentile results are present, but the handout does not supply one definitive numerical BDP result.
- **Weeks 05–06:** The current handout files appear cross-labelled against the syllabus. Week 05 contains socket-backlog work as well as DNS/web-load measurements; the one-page Week 06 PDF contains HTTP framing output. The files remain in place and the weekly READMEs describe their actual contents.
- **Weeks 08–10:** The PDFs include implementation fragments and diagnostic attempts, but also missing executables, command errors, or missing capture files. These are not marked as completed validation.
- **Weeks 11–24:** Their READMEs were prepared from the official skill objectives. Add the actual instructor handout, source/configuration, captures, output, and measurements when available.

## Working with the lab material

The existing exercises use Ubuntu/WSL2 and Linux networking tools such as network namespaces, veth pairs, `iproute2`, `tc netem`, TBF, iPerf3, netcat, tcpdump, TShark/Wireshark, Python, Scapy, pytest, C sockets, and epoll. The course objectives also name FRRouting, Open vSwitch, Kea, BIND9, and Ansible.

> [!WARNING]
> Run network experiments in an isolated lab. Review scripts before execution, check for existing namespaces/qdiscs, and do not create loops or generate disruptive traffic on production, campus, or shared networks.

---

<div align="center">
  <sub><a href="../README.md">Course overview</a> · <strong>25CS2208E</strong> · 24 practical skills</sub>
</div>
