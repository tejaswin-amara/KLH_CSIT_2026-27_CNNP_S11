<div align="center">

# Week 18 / 24 · Skill session 18

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO4-BELOW_THE_IP_ADDRESS-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>18 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO4</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 18 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Configure VLANs, spanning tree, and Link Aggregation Control Protocol (LACP), examine physical media characteristics, and diagnose silent network faults.

## Session map

```mermaid
flowchart LR
A["Access VLANs"] --> B["802.1Q trunks"]
B --> C["STP loop-free tree"]
C --> D["LACP bundle"]
D --> E["Physical link budget and counters"]
```
## 🧠 Learning focus

- VLAN separation and access-port membership.
- 802.1Q trunks and VLAN transport between switches.
- Spanning Tree Protocol (STP) and loop-free Layer 2 topologies.
- Link aggregation with LACP.
- Link-aggregation hashing and per-flow distribution.
- Physical media characteristics and media budgets.
- Faults that do not necessarily produce a clear application error, such as VLAN mismatch, blocked ports, incorrect trunk membership, or uneven link utilization.

## ⚙️ Suggested lab workflow

1. Draw the switch/link topology and list the VLANs and endpoint port assignments.
2. Configure access ports and trunks according to the topology.
3. Verify VLAN membership and end-to-end reachability within and between the intended VLANs.
4. Configure STP and inspect root bridge, port roles, and forwarding/blocking states.
5. Create the required redundant Layer 2 path only in the lab and verify that STP prevents a forwarding loop.
6. Configure an LACP bundle at both ends and verify negotiation and member-link status.
7. Generate multiple flows and inspect how traffic is distributed across the aggregate.
8. Inspect physical link status, speed/duplex, counters, and the media characteristics required by the task.
9. Diagnose an injected silent fault using a hypothesis, a targeted test, and captured evidence.

## Evidence to add

- Topology diagram and VLAN/port matrix.
- Switch configuration for VLANs, trunks, STP, and LACP.
- STP state and LACP neighbor/member output.
- Per-link traffic counters under multiple flows.
- Physical-media budget or specification notes.
- Fault diagnosis with before/after verification.

## ✅ Validation checklist

- [ ] Access ports carry only their intended VLANs.
- [ ] Trunks transport the required VLANs.
- [ ] STP maintains a loop-free forwarding topology.
- [ ] LACP members are negotiated and active at both ends.
- [ ] Hashing and traffic distribution are measured with more than one flow.
- [ ] The injected fault is diagnosed and verified without unrelated changes.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 18 topology, switch configuration, link tests, and results have not yet been uploaded.

---

<div align="center">
  <sub>[← Week 17](../Week 17/README.md) · [All 24 skills](../README.md) · [Week 19 →](../Week 19/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 17](../Week 17/README.md) · [All 24 skills](../README.md) · [Week 19 →](../Week 19/README.md) · <strong>25CS2208E</strong></sub>
</div>
