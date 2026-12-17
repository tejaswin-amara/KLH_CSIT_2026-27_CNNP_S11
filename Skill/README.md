# Computer Networks and Network Programming — Skills

**Course:** Computer Networks and Network Programming  
**Course code:** 25CS2208E  
**Repository area:** `Skill/`

This directory contains the weekly handouts, packet captures, scripts, measurements, and supporting evidence for the course. The syllabus contains 24 practical skills. The repository currently has material for Weeks 01–10; Weeks 11–24 are listed below as the remaining course scope and do not yet have corresponding folders or handouts here.

## Weekly material

| Week | Skill | Main focus | Repository evidence |
|---|---|---|---|
| [01](./Week%2001/README.md) | Encapsulation Builder | Protocol headers, encapsulation overhead, packet inspection | Two PDFs and a PCAPNG capture |
| [02](./Week%2002/README.md) | Three-Point Capture | Packet flow at sender, router, and receiver; delay and loss | PDF and three packet captures |
| [03](./Week%2003/README.md) | Queueing Curve, Little’s Law, and Buffer Analysis | Bottleneck capacity, queueing delay, packet loss, buffer behavior | PDF, shell topology script, two PCAPNG files, graph |
| [04](./Week%2004/README.md) | Percentiles, BDP, and Buffer Analysis | Throughput and latency baselines, percentile analysis, packet capture | PDF |
| [05](./Week%2005/README.md) | Socket Walkthrough, Backlog, and HTTP Framing | Listen backlog, delayed accept, concurrent clients; this handout also contains DNS and web-load measurements | PDF |
| [06](./Week%2006/README.md) | DNS Resolution and Web Page Load Analysis | Official syllabus topic; the file currently stored here contains HTTP message-framing output | PDF; see the cross-lab note in the README |
| [07](./Week%2007/README.md) | I/O Model Comparison and Memory Budget Analysis | fork, thread, select, and epoll under concurrent workloads | PDF, three run logs, three CSVs, averages, image |
| [08](./Week%2008/README.md) | Level-Triggered and Edge-Triggered I/O, and Backpressure | epoll LT/ET, non-blocking reads, high/low watermarks | PDF |
| [09](./Week%2009/README.md) | TCP State Machine, Sequence Numbers, and Reassembler | TCP close states, sequence unwrapping, out-of-order reassembly | PDF |
| [10](./Week%2010/README.md) | RTO Estimation and Loss Recovery | RTT estimation, timeout backoff, duplicate ACKs, NewReno recovery | PDF |
| 11 | Slow Start, AIMD Convergence, and Buffer Sizing | Congestion-window growth and buffer sizing | Syllabus only; no folder yet |
| 12 | Mathis Model and TLS | Throughput prediction and TLS measurement | Syllabus only; no folder yet |
| 13 | Prefix Explorer, Address Planning, and Route Summarization | Subnetting and scalable prefix allocation | Syllabus only; no folder yet |
| 14 | DHCP Configuration and Troubleshooting | DHCP service setup and client fault diagnosis | Syllabus only; no folder yet |
| 15 | Longest-Prefix Matching, SPF, and Count-to-Infinity | Forwarding lookup and routing convergence behavior | Syllabus only; no folder yet |
| 16 | Convergence Budget, NAT, and Overlay MTU | Route convergence, translation, and encapsulation MTU | Syllabus only; no folder yet |
| 17 | CRC and Broadcast-Storm Analysis | Error detection and Layer 2 loop behavior | Syllabus only; no folder yet |
| 18 | VLAN, Spanning Tree, LACP, and Physical Media | Switching configuration and physical-link diagnosis | Syllabus only; no folder yet |
| 19 | RF Link Budget, MCS Ladder, and CSMA Airtime Analysis | Wireless link budget and channel airtime | Syllabus only; no folder yet |
| 20 | Channel Planning, Airtime Fairness, and Constrained Links | Wireless channel and airtime planning | Syllabus only; no folder yet |
| 21 | Availability Chain, Cardinality, and Flow Sampling | Service availability and network observability | Syllabus only; no folder yet |
| 22 | Filtering, Token Bucket, and Tunnel Overhead | Packet filtering, rate limiting, and tunnels | Syllabus only; no folder yet |
| 23 | Playout Buffer, E-Model, and Media Bandwidth | Real-time media quality and bandwidth | Syllabus only; no folder yet |
| 24 | Queue Disciplines, Multicast, and PTP | Queue scheduling, multicast, and time synchronization | Syllabus only; no folder yet |

## Important handout and evidence notes

- **Week 03:** The handout reports the 5 Mbps bottleneck experiment, but explicitly says that the buffer-limit measurements and the Little’s Law backlog/queue-delay validation are not verified in the submitted evidence. The README does not present those values as confirmed results.
- **Weeks 05–06:** The current files appear cross-labelled relative to the supplied syllabus. The Week 05 PDF contains socket-backlog work and DNS/web-load measurements; the one-page Week 06 PDF contains HTTP request-framing output. The weekly READMEs describe the contents actually present instead of silently moving or renaming files.
- **Week 04:** The handout contains throughput and latency-percentile measurements. It does not record one definitive BDP calculation, so the formula is documented without inventing a measured BDP.
- **Weeks 08–10:** These PDFs include code fragments and test attempts, but their transcripts also show missing executables, command errors, or missing capture files. These are marked as incomplete validation where applicable.

## Tools used across the labs

The handouts use Ubuntu/WSL2 and common Linux networking and programming tools, including network namespaces, veth pairs, iproute2, `tc netem`, TBF, iPerf3, netcat, tcpdump, TShark/Wireshark, Python, Scapy, pytest, C sockets, and epoll.

## Reproducing experiments safely

Many exercises change network state and require elevated privileges. Review each command before running it. In particular, check the target interface and existing qdisc before using `tc qdisc replace` or deleting a qdisc; use isolated namespaces where possible. Run packet captures in a lab environment, not on networks where you lack permission to capture traffic.

## Folder conventions

- Each available week has its own README with its objective, concepts, actual evidence, artifacts, and any validation limitations.
- Packet captures are retained as supplied and can be opened with Wireshark or inspected with TShark.
- The weekly READMEs distinguish files that are present from outputs that are merely shown or attempted in a PDF.
