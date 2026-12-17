<div align="center">

# Week 11 / 24 · Skill session 11

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>11 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 11 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Analyze TCP slow start and AIMD congestion control, observe congestion-window convergence, and evaluate buffer-sizing effects.

## Session map

```mermaid
flowchart LR
A["New TCP flow"] --> B["Slow start"]
B --> C["ssthresh"]
C --> D["AIMD congestion avoidance"]
D --> E["Loss signal and cwnd reduction"]
E --> F["Buffer delay and goodput"]
```
## 🧠 Learning focus

- TCP congestion window (cwnd) and slow-start threshold (ssthresh).
- Slow start and the transition to congestion avoidance.
- Additive increase and multiplicative decrease (AIMD).
- Congestion signals, including packet loss and duplicate acknowledgements.
- The effect of queue and buffer size on throughput, delay, and packet drops.
- How competing TCP flows share a bottleneck and approach a stable operating point.

## ⚙️ Suggested lab workflow

1. Build a controlled sender–router–receiver path, preferably with Linux network namespaces and veth interfaces.
2. Establish a baseline with no intentional impairment. Record RTT, throughput, and the interface/qdisc configuration.
3. Generate a long-lived TCP flow and observe its congestion window over time. Use the assigned measurement method (for example, socket TCP information, iPerf3 output, or a packet capture).
4. Introduce a defined bottleneck and, where required by the handout, controlled delay or loss.
5. Plot cwnd against time and identify slow start, congestion avoidance, and the response to congestion.
6. Repeat with different buffer limits while keeping the offered workload and bottleneck conditions controlled.
7. Compare single-flow and competing-flow behavior when required by the lab instructions.

## 📊 Measurements to record

| Measurement | Why it matters |
|---|---|
| cwnd and ssthresh over time | Shows TCP's congestion-control phases |
| RTT distribution | Shows queueing and path-delay changes |
| Sender/receiver throughput | Shows achieved goodput |
| Retransmissions and packet drops | Identifies congestion signals |
| Queue occupancy/backlog | Shows how much data accumulates |
| Buffer limit | Allows comparison of delay, drops, and utilization |

## 📁 Expected evidence to add

- The assigned Week 11 handout or task sheet.
- Topology/configuration notes and commands.
- Packet capture or TCP-state/cwnd logs.
- Buffer-sweep results in CSV or a table.
- cwnd-versus-time and buffer-versus-delay plots.
- A short comparison explaining the observed AIMD behavior.

## ✅ Validation checklist

- [ ] Baseline and impaired runs use documented, repeatable settings.
- [ ] Slow-start and congestion-avoidance phases are identified from evidence.
- [ ] Congestion events are correlated with cwnd changes.
- [ ] Buffer-size comparisons include both latency and loss, not throughput alone.
- [ ] Results include units, test duration, and the workload used.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 11 lab handout, scripts, captures, and measured results have not yet been added.

---

<div align="center">
  <sub>[← Week 10](../Week 10/README.md) · [All 24 skills](../README.md) · [Week 12 →](../Week 12/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 10](../Week 10/README.md) · [All 24 skills](../README.md) · [Week 12 →](../Week 12/README.md) · <strong>25CS2208E</strong></sub>
</div>
