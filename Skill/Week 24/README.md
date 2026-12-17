<div align="center">

# Week 24 / 24 · Skill session 24

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO6-REAL-TIME%2C_MULTICAST_AND_QoS-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>24 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO6</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 24 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Configure and compare queue disciplines, implement multicast communication, examine Precision Time Protocol (PTP) synchronization, and rehearse the real-time performance validation gate.

## Session map

```mermaid
flowchart LR
A["Traffic classes"] --> B["Queue discipline and DiffServ"]
B --> C["p50 / p99 under contention"]
D["Multicast sender"] --> E["Group membership"]
F["PTP grandmaster"] --> G["Clock synchronization"]
C --> H["Real-time validation gate"]
E --> H
G --> H
```
## 🧠 Learning focus

### Queue disciplines and QoS

- FIFO, priority queuing, and fair queuing.
- Queue behavior under sustained contention.
- DiffServ markings and traffic classification.
- Policing versus shaping.
- Queue-delay and loss bounds, where supported by the configured discipline.

### Multicast

- Multicast addressing and group membership.
- Receiver join/leave behavior.
- IGMP and multicast group management.
- Forwarding multicast traffic only where group membership and network configuration permit it.

### Precision Time Protocol

- PTP clock roles and synchronization.
- Offset and path-delay measurement.
- Clock accuracy and synchronization behavior.
- Why accurate time matters for coordinated real-time systems and measurements.

## ⚙️ Suggested lab workflow

1. Define the real-time traffic classes and performance targets supplied by the instructor.
2. Configure the required queue disciplines and QoS markings.
3. Generate competing traffic and measure throughput, queueing delay, drops, and latency percentiles.
4. Compare FIFO, priority, or fair-queuing behavior using the same workload.
5. Configure multicast sender and receivers; observe group joins, leaves, and delivery.
6. Configure or inspect PTP synchronization and record clock offset/accuracy indicators.
7. Build an end-to-end delay and jitter budget, naming each measured path component.
8. Run the real-time performance gate under sustained contention and compare p50/p99 results with the assigned targets.

## 🏁 Real-time validation gate

The course handout describes the final performance evaluation in terms of p50/p99 distributions under sustained contention, with every path component named, measured, and totalled. Record the actual target values from the assigned task; do not substitute arbitrary thresholds.

| Gate item | Evidence |
|---|---|
| Queue/QoS behavior | Configuration, counters, and latency/loss measurements |
| Multicast delivery | Sender/receiver configuration and membership evidence |
| PTP synchronization | Offset, delay, and synchronization status |
| End-to-end latency | Component budget and p50/p99 measurements |
| Sustained contention | Workload description and repeatable test output |

## 📁 Expected evidence to add

- Queue discipline and QoS configuration.
- Traffic-class and marking policy.
- Multicast configuration and packet capture.
- PTP configuration and synchronization output.
- End-to-end delay/jitter budget.
- Final p50/p99 performance report under sustained contention.

## ✅ Validation checklist

- [ ] Queue disciplines are compared under the same offered workload.
- [ ] Policing and shaping are distinguished.
- [ ] Multicast group membership and delivery are verified.
- [ ] PTP synchronization status and measured offsets are recorded.
- [ ] The delay budget accounts for every relevant path component.
- [ ] Final p50/p99 values are compared against the assigned performance targets.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 24 queue, multicast, PTP, or real-time validation evidence has been uploaded.

---

<div align="center">
  <sub>[← Week 23](../Week%2023/README.md) · [All 24 skills](../README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 23](../Week 23/README.md) · [All 24 skills](../README.md) · [Course overview](../../README.md) · <strong>25CS2208E</strong></sub>
</div>
