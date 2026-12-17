<div align="center">

# Week 02 · Three-Point Capture

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO1-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/CAPTURES_PRESENT-08872b?style=flat-square)](#repository-status)

<sub>The Network as a Measured System · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · CAPTURES PRESENT:** The handout and three PCAP captures are present. The numerical observations below describe the submitted run, not universal network baselines.

---

## 🎯 Objective

Build a small routed Linux topology and capture the same traffic at three observation points. Compare packet visibility, IP TTL, delay, and TCP behavior as traffic crosses the router.

## 🗺️ Topology

```
host1                         router                         host2
10.0.1.1/30  ---  10.0.1.2/30 | 10.0.2.1/30  ---  10.0.2.2/30
 veth-h1              veth-r1 | veth-r2              veth-h2
 capture: cap1.pcap       cap2.pcap                  cap3.pcap
```

The handout creates three network namespaces (host1, router, host2), connects them with two veth pairs, enables IPv4 forwarding on the router, and adds static routes between the two /30 networks.

## 🧪 Experiment

1. Create the namespaces and veth pairs.
2. Assign the addresses shown above and configure routes.
3. Verify host1-to-host2 reachability.
4. Apply a 20 ms delay and 1% packet-loss impairment to the router egress using `tc netem`.
5. Capture traffic at host1, the router, and host2.
6. Transfer data over TCP using netcat on port 1234.
7. Compare TTL values and use Wireshark/TShark to inspect retransmissions and duplicate ACKs.
8. Use MTR to compare hop-by-hop latency.

## 📊 Recorded observations

| Measurement | Handout observation |
|---|---|
| Baseline ping | Host2 replies with TTL 63, consistent with one routed hop |
| Baseline packet loss | 0% |
| Router egress impairment | 20 ms delay and 1% configured loss |
| Capture counters | 13 packets at host1, 13 at router, and 14 at host2 in the shown run |
| MTR to router | Approximately 0.1 ms average RTT |
| MTR to host2 | Approximately 20.3 ms average RTT |
| TCP inspection | Wireshark shows retransmission and duplicate-ACK evidence on port 1234 |

A routed packet's TTL is decremented by the router. The three captures make it possible to distinguish the packet as observed before forwarding, at the router, and after forwarding.

## 📁 Files

| File | Description |
|---|---|
| [CNNP_Skill2.pdf](./CNNP_Skill2.pdf) | Handout, topology setup, commands, observations, and analysis |
| [cap1.pcap](./cap1.pcap) | Capture at host1 |
| [cap2.pcap](./cap2.pcap) | Capture at the router |
| [cap3.pcap](./cap3.pcap) | Capture at host2 |

## Analysis prompts

- Which packets are visible at all three capture points?
- Where does the TTL change, and why?
- How does the configured egress delay appear in the MTR results?
- What retransmission/duplicate-ACK patterns are visible in the TCP trace?

## 🧹 Cleanup

Delete only the namespaces created for this experiment after stopping capture processes. Check namespace names before deleting them so that unrelated lab environments are not affected.

---

<div align="center">
  <sub>[← Week 01](../Week 01/README.md) · [All 24 skills](../README.md) · [Week 03 →](../Week 03/README.md) · <strong>25CS2208E</strong></sub>
</div>
