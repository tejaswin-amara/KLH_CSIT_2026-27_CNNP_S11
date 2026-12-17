# Computer Networks and Network Programming — Skills

**Course:** Computer Networks and Network Programming  
**Course code:** 25CS2208E  
**Repository area:** `Skill/`

This directory contains weekly handouts, packet captures, scripts, measurements, and supporting evidence for the course. It follows the 24 practical skills listed in the course handout's Skilling Course Delivery Plan (pages 19–20).

## Weekly material

| Week | Skill | Main focus | Repository status |
|---|---|---|---|
| [01](./Week%2001/README.md) | Encapsulation Builder | Protocol headers, encapsulation overhead, packet inspection | PDF, capture, and README |
| [02](./Week%2002/README.md) | Three-Point Capture | Packet flow at sender, router, and receiver; delay and loss | PDF, captures, and README |
| [03](./Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | Bottleneck capacity, queueing delay, packet loss, buffer behavior | PDF, script, captures, graph, and README |
| [04](./Week%2004/README.md) | Percentiles, BDP, and Buffer Analysis | Throughput and latency baselines, percentile analysis, packet capture | PDF and README |
| [05](./Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | Listen backlog, delayed accept, concurrent clients; handout also contains DNS/web-load measurements | PDF and README |
| [06](./Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | DNS caching, TTL, resolution, and page-load timing | Stored PDF contains HTTP framing output; see README |
| [07](./Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | fork, thread, select, and epoll under concurrent workloads | PDF, logs, CSVs, image, and README |
| [08](./Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | epoll LT/ET, non-blocking reads, high/low watermarks | PDF and README |
| [09](./Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | TCP close states, sequence unwrapping, out-of-order reassembly | PDF and README |
| [10](./Week%2010/README.md) | RTO Estimation and Loss Recovery | RTT estimation, timeout backoff, duplicate ACKs, NewReno recovery | PDF and README |
| [11](./Week%2011/README.md) | Slow Start, AIMD Convergence, and Buffer Sizing | Congestion-window behavior and buffer effects | README scaffold; lab evidence pending |
| [12](./Week%2012/README.md) | Mathis Model and TLS | Throughput prediction, TLS configuration, and measurement | README scaffold; lab evidence pending |
| [13](./Week%2013/README.md) | Prefix Explorer, Address Planning, and Route Summarization | Subnetting, VLSM, scalable allocation, and aggregation | README scaffold; lab evidence pending |
| [14](./Week%2014/README.md) | DHCP Configuration and Troubleshooting | DHCP service configuration and client fault diagnosis | README scaffold; lab evidence pending |
| [15](./Week%2015/README.md) | Longest-Prefix Matching, SPF, and Count-to-Infinity | Route lookup, shortest paths, and distance-vector loops | README scaffold; lab evidence pending |
| [16](./Week%2016/README.md) | Convergence Budget, NAT, and Overlay MTU | Routing convergence, translation, and encapsulation MTU | README scaffold; lab evidence pending |
| [17](./Week%2017/README.md) | CRC and Broadcast-Storm Analysis | CRC error detection and Layer 2 loop behavior | README scaffold; lab evidence pending |
| [18](./Week%2018/README.md) | VLAN, Spanning Tree, LACP, and Physical Media | Switching, loop prevention, link aggregation, and media | README scaffold; lab evidence pending |
| [19](./Week%2019/README.md) | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | Wireless link budget, modulation rates, and airtime | README scaffold; lab evidence pending |
| [20](./Week%2020/README.md) | Channel Planning, Airtime Fairness, and Constrained Links | Wireless channel planning and shared airtime | README scaffold; lab evidence pending |
| [21](./Week%2021/README.md) | Availability Chain, Cardinality, and Flow Sampling | End-to-end availability and observability trade-offs | README scaffold; lab evidence pending |
| [22](./Week%2022/README.md) | Filtering, Token Bucket, and Tunnel Overhead | Packet policies, rate limiting, tunnels, and fault diagnosis | README scaffold; lab evidence pending |
| [23](./Week%2023/README.md) | Playout Buffer, E-Model, and Media Bandwidth | Real-time media delay, jitter, quality, and bandwidth | README scaffold; lab evidence pending |
| [24](./Week%2024/README.md) | Queue Disciplines, Multicast, and PTP | QoS queues, multicast, time synchronization, and final validation | README scaffold; lab evidence pending |

## Important handout and evidence notes

- **Week 03:** The handout reports the 5 Mbps bottleneck experiment, but explicitly says that the buffer-limit measurements and the Little’s Law backlog/queue-delay validation are not verified in the submitted evidence.
- **Weeks 05–06:** The current files appear cross-labelled relative to the syllabus. The Week 05 PDF contains socket-backlog work and DNS/web-load measurements; the one-page Week 06 PDF contains HTTP request-framing output. The weekly READMEs describe the files actually present.
- **Week 04:** The handout contains throughput and latency-percentile measurements but does not record one definitive BDP calculation.
- **Weeks 08–10:** The PDFs contain code fragments and test attempts, with missing executables, command errors, or missing capture files. The weekly READMEs distinguish planned validation from verified results.
- **Weeks 11–24:** The directories and READMEs were created from the course handout's skilling-session objectives and the supplied 24-skill outline. They are documentation scaffolds, not evidence that these experiments have been completed. Add the assigned handouts, code, configurations, captures, measurements, and results as they become available.

## Tools used across the labs

The existing handouts use Ubuntu/WSL2 and common Linux networking/programming tools, including network namespaces, veth pairs, iproute2, `tc netem`, TBF, iPerf3, netcat, tcpdump, TShark/Wireshark, Python, Scapy, pytest, C sockets, and epoll. Additional tools for the later routing, switching, wireless, observability, and QoS exercises should be recorded in their respective weekly READMEs when used.

## Reproducing experiments safely

Many exercises change network state and require elevated privileges. Review each command before running it. Check the target interface and existing qdisc before modifying or deleting qdiscs; use isolated namespaces and lab-only switch/wireless topologies wherever possible. Do not generate Layer 2 loops, broadcast storms, or disruptive traffic on production, campus, or shared networks.

## Folder conventions

- Each week has its own README describing the syllabus objective, technical scope, suggested workflow, evidence to collect, and validation checks.
- A README scaffold does not imply that the lab has been performed or passed.
- Packet captures, source files, configurations, measurements, and screenshots should be retained alongside the corresponding weekly README.
- Record test conditions, units, topology, and limitations with every reported result.
