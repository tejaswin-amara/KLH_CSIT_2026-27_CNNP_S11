# Week 18 — VLAN, Spanning Tree, LACP, and Physical Media

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO4 — Below the IP Address

## Syllabus objective

Configure VLANs, spanning tree, and Link Aggregation Control Protocol (LACP), examine physical media characteristics, and diagnose silent network faults.

## Learning focus

- VLAN separation and access-port membership.
- 802.1Q trunks and VLAN transport between switches.
- Spanning Tree Protocol (STP) and loop-free Layer 2 topologies.
- Link aggregation with LACP.
- Link-aggregation hashing and per-flow distribution.
- Physical media characteristics and media budgets.
- Faults that do not necessarily produce a clear application error, such as VLAN mismatch, blocked ports, incorrect trunk membership, or uneven link utilization.

## Suggested lab workflow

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

## Validation checklist

- [ ] Access ports carry only their intended VLANs.
- [ ] Trunks transport the required VLANs.
- [ ] STP maintains a loop-free forwarding topology.
- [ ] LACP members are negotiated and active at both ends.
- [ ] Hashing and traffic distribution are measured with more than one flow.
- [ ] The injected fault is diagnosed and verified without unrelated changes.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 18 topology, switch configuration, link tests, and results have not yet been uploaded.
