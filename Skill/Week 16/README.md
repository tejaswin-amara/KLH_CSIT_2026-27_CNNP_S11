<div align="center">

# Week 16 · Convergence Budget, NAT, and Overlay MTU

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO3-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/STATUS-PREPARATION%20SCAFFOLD-8534f3?style=flat-square)](#repository-status)

<sub>Addressing, Routing & Internetworking · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · Preparation scaffold:** This page is based on the course handout's skill objective. No Week 16 handout, implementation, configuration, capture, or measured result has been added to this folder yet.

---

## 🎯 Syllabus objective

Measure routing convergence time, configure Network Address Translation (NAT), analyze overlay MTU constraints, and diagnose faults that can produce similar connectivity symptoms.

## 🧠 Learning focus

- Routing convergence after a link or next-hop failure.
- Route selection and failover behavior.
- NAT translation and state tracking.
- Encapsulation overhead in overlay networks.
- Effective inner-packet MTU and path-MTU discovery.
- Fragmentation, packet-too-big signaling, and black-hole symptoms.
- Distinguishing routing, NAT, firewall, and MTU faults using controlled tests.

The broader CO3 course context includes OSPF convergence and a dual-uplink design without traffic black-holing. The handout's stated design target is OSPF convergence within five seconds; treat that as a course target where it applies to the assigned topology, not as a result already achieved here.

## ⚙️ Suggested lab workflow

1. Document the underlay and overlay topology, interfaces, prefixes, and expected routes.
2. Record the stable routing table and baseline reachability.
3. Trigger a controlled link/route failure and timestamp detection, route change, and successful recovery.
4. Configure the NAT behavior required by the topology and inspect translation/state entries.
5. Calculate overlay overhead from the encapsulation headers used in the task.
6. Determine the maximum inner packet size that fits the underlay MTU.
7. Test packet sizes around the expected boundary and inspect fragmentation or ICMP packet-too-big behavior.
8. Compare symptoms from an MTU issue with symptoms caused by route, NAT, or filtering errors.
9. Restore the baseline and verify the second path does not black-hole traffic.

## 📊 Measurements to record

- Failure injection and restoration timestamps.
- Route convergence and traffic-loss interval.
- NAT rules and translation/state entries.
- Underlay MTU, encapsulation overhead, and resulting inner MTU.
- Successful and failing packet sizes.
- Packet captures and relevant routing/firewall counters.

## 📁 Expected evidence to add

- Topology and routing/NAT configuration.
- Before/after route snapshots.
- Convergence timing table or graph.
- MTU calculation and boundary-test output.
- Packet captures and fault-isolation notes.

## ✅ Validation checklist

- [ ] Convergence time is measured from a defined event to a defined recovery condition.
- [ ] Traffic continues over the intended alternate path.
- [ ] NAT translations match the required source/destination behavior.
- [ ] Overlay overhead is included in the MTU calculation.
- [ ] Similar connectivity symptoms are distinguished by evidence.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 16 topology, NAT rules, overlay configuration, fault scenarios, and measurements have not yet been uploaded.

---

<div align="center">
  <sub>[← Week 15](../Week 15/README.md) · [All 24 skills](../README.md) · [Week 17 →](../Week 17/README.md) · <strong>25CS2208E</strong></sub>
</div>
