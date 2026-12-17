# Week 20 — Channel Planning, Airtime Fairness, and Constrained Links

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO4 — Below the IP Address

## Syllabus objective

Develop wireless channel plans, evaluate airtime fairness, and analyze performance limitations in bandwidth-constrained links.

## Learning focus

- Channel selection and reuse across nearby wireless cells.
- Channel width, overlap, co-channel contention, and adjacent-channel interference.
- Airtime as a shared resource among clients with different PHY rates.
- Airtime fairness and the effect of slow or distant clients.
- Roaming and client distribution where included in the lab topology.
- Performance constraints on narrow-bandwidth or low-duty-cycle links.
- The distinction between throughput, utilization, latency, and airtime.

The wider CO4 syllabus also covers frequency bands, roaming, Wi-Fi 6/7, and constrained links. Include these topics where the assigned exercise requires them.

## Suggested lab workflow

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

## Validation checklist

- [ ] Channel choices are documented for each access point.
- [ ] Airtime is measured rather than inferred from PHY rate alone.
- [ ] Fairness comparisons use the same workload and observation interval.
- [ ] Constrained-link settings are recorded.
- [ ] Results include both throughput and latency effects.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 20 channel plan, wireless measurements, simulation, or results have been uploaded.
