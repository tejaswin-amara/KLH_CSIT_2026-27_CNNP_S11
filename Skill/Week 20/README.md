<div align="center">

# Week 20 / 24 · Skill session 20

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO4-BELOW_THE_IP_ADDRESS-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>20 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO4</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 20 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Develop wireless channel plans, evaluate airtime fairness, and analyze performance limitations in bandwidth-constrained links.

## Session map

```mermaid
flowchart LR
A["Site and channel map"] --> B["Channel reuse and overlap"]
B --> C["Client airtime demand"]
C --> D["Airtime fairness"]
D --> E["Constrained link"]
E --> F["Throughput and latency"]
```
## 🧠 Learning focus

- Channel selection and reuse across nearby wireless cells.
- Channel width, overlap, co-channel contention, and adjacent-channel interference.
- Airtime as a shared resource among clients with different PHY rates.
- Airtime fairness and the effect of slow or distant clients.
- Roaming and client distribution where included in the lab topology.
- Performance constraints on narrow-bandwidth or low-duty-cycle links.
- The distinction between throughput, utilization, latency, and airtime.

The wider CO4 syllabus also covers frequency bands, roaming, Wi-Fi 6/7, and constrained links. Include these topics where the assigned exercise requires them.

## ⚙️ Suggested lab workflow

1. Map the available access points, channels, channel widths, client locations, and expected coverage areas.
2. Propose a channel plan that reduces avoidable overlap and co-channel contention.
3. Document the rationale for each channel and width choice.
4. Run a baseline workload and record client PHY rates, airtime, retries, throughput, and latency.
5. Add clients with different link rates or traffic demands and observe how airtime is shared.
6. Compare default scheduling with any airtime-fairness mechanism available in the assigned environment.
7. Apply a constrained-link condition (as specified by the task) and measure its effect on goodput and latency.
8. Compare before/after channel plans under a consistent workload.

## Evidence to add

- Site/topology map and channel-allocation table.
- Channel widths and overlap rationale.
- Client rate and airtime observations.
- Throughput, latency, and retry measurements.
- Airtime-fairness comparison.
- Constrained-link configuration and results.

## ✅ Validation checklist

- [ ] Channel choices are documented for each access point.
- [ ] Airtime is measured rather than inferred from PHY rate alone.
- [ ] Fairness comparisons use the same workload and observation interval.
- [ ] Constrained-link settings are recorded.
- [ ] Results include both throughput and latency effects.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 20 channel plan, wireless measurements, simulation, or results have been uploaded.

---

<div align="center">
  <sub>[← Week 19](../Week 19/README.md) · [All 24 skills](../README.md) · [Week 21 →](../Week 21/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 19](../Week 19/README.md) · [All 24 skills](../README.md) · [Week 21 →](../Week 21/README.md) · <strong>25CS2208E</strong></sub>
</div>
