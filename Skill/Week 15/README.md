<div align="center">

# Week 15 · Longest-Prefix Matching, Shortest-Path First (SPF), and Count-to-Infinity

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO3-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/STATUS-PREPARATION%20SCAFFOLD-8534f3?style=flat-square)](#repository-status)

<sub>Addressing, Routing & Internetworking · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · Preparation scaffold:** This page is based on the course handout's skill objective. No Week 15 handout, implementation, configuration, capture, or measured result has been added to this folder yet.

---

## 🎯 Syllabus objective

Examine longest-prefix matching, analyze shortest-path routing, and demonstrate the count-to-infinity problem in distance-vector routing.

## 🧠 Learning focus

### Longest-prefix matching

- A router may have several routes matching a destination address.
- The route with the most specific (longest) matching prefix is selected.
- Understand the difference between route specificity, administrative preference, and metric.

### Shortest-path first

- Model a routed network as a graph of routers and weighted links.
- Use the Shortest-Path First (SPF) approach to calculate least-cost paths.
- Understand how link-state information is used to build a topology database and derive routes.

### Count-to-infinity

- Observe how distance-vector routers can form a routing loop after a route failure.
- Track successive metric updates as routers learn stale information from one another.
- Examine loop-mitigation techniques covered by the course, such as split horizon, route poisoning, and hold-down behavior.

## ⚙️ Suggested lab workflow

1. Create a small topology with multiple possible routes to a destination.
2. Populate a routing table with overlapping prefixes and verify which route wins for selected destination addresses.
3. Build a weighted graph and calculate the SPF path cost and next hop.
4. Configure or simulate a distance-vector topology with a route that can fail.
5. Withdraw the route and observe the exchange of distance-vector updates.
6. Record how the metric evolves and how the routing loop is eventually resolved or suppressed.
7. Apply the mitigation mechanisms specified by the task and repeat the failure scenario.

## 📁 Expected evidence to add

- Topology diagram and link metrics.
- Routing-table snapshots before and after a route change.
- Longest-prefix lookup test cases and expected next hops.
- SPF calculation or routing-daemon output.
- Distance-vector update log showing count-to-infinity behavior.
- Comparison with the applied loop-prevention mechanisms.

## ✅ Validation checklist

- [ ] Overlapping prefixes select the most-specific matching route.
- [ ] SPF costs and next hops match the documented topology.
- [ ] Route withdrawal behavior is captured.
- [ ] Count-to-infinity is demonstrated or simulated with evidence.
- [ ] Mitigation behavior is compared using the same failure scenario.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 15 topology, routing configuration, simulation, or output has been uploaded.

---

<div align="center">
  <sub>[← Week 14](../Week 14/README.md) · [All 24 skills](../README.md) · [Week 16 →](../Week 16/README.md) · <strong>25CS2208E</strong></sub>
</div>
