<div align="center">

# Week 13 / 24 · Skill session 13

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO3-ADDRESSING_AND_ROUTING-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>13 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO3</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 13 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Design an efficient and scalable IP addressing scheme using subnetting, prefix allocation, and route summarization.

## Session map

```mermaid
flowchart LR
A["Host requirements"] --> B["Apply growth allowance"]
B --> C["VLSM prefix allocation"]
C --> D["Non-overlapping subnets"]
D --> E["Route summarization"]
E --> F["Validate coverage"]
```
## 🧠 Learning focus

- IPv4 prefix notation and subnet arithmetic.
- Network address, usable host range, and broadcast address.
- Variable Length Subnet Masking (VLSM).
- Allocating address blocks according to host requirements.
- Reserving space for future growth and avoiding overlapping allocations.
- Route aggregation and summarization.
- Reading and validating routing-table prefixes.
- IPv6 addressing where included in the assigned topology.

The course handout's broader CO3 design context calls for an address plan that can accommodate 60% growth. Apply that requirement when it is part of the instructor's task.

## ⚙️ Suggested lab workflow

1. List each network segment, its current host requirement, and any reserved infrastructure addresses.
2. Apply the stated growth allowance before choosing prefix lengths.
3. Allocate the largest required networks first, then allocate smaller subnets without overlap.
4. Record each subnet's prefix, mask, network address, usable range, broadcast address, and remaining capacity.
5. Group adjacent networks where a valid aggregate route can represent them.
6. Verify that each summary covers the intended networks and does not unintentionally include unrelated address space.
7. Validate the plan using a subnet calculator or a small script, then check representative routes in a routing table.

## 🗺️ Address-plan table

Use a table like this for the submitted design:

| Segment | Required hosts | Growth-adjusted hosts | Prefix | Network | Usable range | Broadcast |
|---|---:|---:|---|---|---|---|
| To be completed | — | — | — | — | — | — |

Do not fill this table with assumed network requirements; use the topology and host counts in the assigned task.

## 📁 Expected evidence to add

- Assigned topology and host requirements.
- Subnet/VLSM calculation sheet or script.
- Completed address-allocation table.
- Route-summary table showing component prefixes and aggregate.
- Validation output demonstrating no overlaps and correct route coverage.

## ✅ Validation checklist

- [ ] All subnets meet their host requirements.
- [ ] The growth allowance is included where required.
- [ ] Allocations do not overlap.
- [ ] Network, usable, and broadcast ranges are correct.
- [ ] Summaries are valid and do not cover unintended networks.
- [ ] IPv6 is included if required by the assigned topology.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 13 topology, address requirements, calculations, and lab evidence have not yet been uploaded.

---

<div align="center">
  <sub>[← Week 12](../Week 12/README.md) · [All 24 skills](../README.md) · [Week 14 →](../Week 14/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 12](../Week 12/README.md) · [All 24 skills](../README.md) · [Week 14 →](../Week 14/README.md) · <strong>25CS2208E</strong></sub>
</div>
