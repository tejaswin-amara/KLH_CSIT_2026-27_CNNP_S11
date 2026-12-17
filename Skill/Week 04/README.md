<div align="center">

# Week 04 · Percentiles, Bandwidth-Delay Product, and Buffer Analysis

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO1-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/HANDOUT_PRESENT-0377ff?style=flat-square)](#repository-status)

<sub>The Network as a Measured System · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · HANDOUT PRESENT:** The PDF contains throughput and latency-percentile measurements. It does not record one definitive numerical BDP result.

---

## 🎯 Objective

Establish a repeatable network baseline, measure TCP bandwidth and ICMP latency, and use latency percentiles to describe the distribution rather than relying only on an average. The skill also introduces the bandwidth-delay product as a way to reason about the amount of data that can be in flight.

## Lab setup

The handout creates two Linux network namespaces connected by a veth pair:

| Endpoint | Namespace | Address |
|---|---|---|
| Server | skill4-test | 192.168.10.1/24 |
| Client | skill4-client | 192.168.10.2/24 |

The lab verifies connectivity with ping, runs an iPerf3 server on port 5201, and measures a 30-second client-to-server transfer. It also captures ICMP and TCP traffic with tcpdump for inspection in Wireshark.

## Recorded baseline

| Measurement | Handout result |
|---|---:|
| Forward TCP throughput | 8.70 Gbit/s |
| Forward retransmissions | 1 |
| Reverse TCP throughput | 8.88 Gbit/s |
| Reverse retransmissions | 24 |
| RTT P50 | 0.100 ms |
| RTT P90 | 0.117 ms |
| RTT P95 | 0.124 ms |
| RTT P99 | 0.159 ms |
| Minimum RTT | 0.076 ms |
| Maximum RTT | 1.160 ms |
| Mean RTT | 0.106 ms |

The results are specific to the virtualized lab environment. A veth/WSL2 path can report multi-gigabit throughput and very low latency; these values should not be treated as a measurement of an external physical network.

## 📐 BDP reference

The bandwidth-delay product estimates the amount of data that can be in flight to fill a path:

**BDP (bytes) = bandwidth (bits/s) × RTT (seconds) ÷ 8**

Use a bandwidth and RTT measured for the same path and direction, and keep units consistent. The submitted handout records throughput and latency percentiles but does not provide one definitive BDP result; no numerical BDP is invented here.

## 🔎 Suggested analysis

- Compare P50 with P95 and P99 to understand the latency tail.
- Compare mean RTT with the maximum and percentile values.
- Compare forward and reverse throughput and retransmission counts.
- Explain why an average alone can hide occasional latency spikes.
- Relate BDP to the amount of data needed in flight to utilize a path.

## 📁 Files

| File | Description |
|---|---|
| [CNNP SKILL 4.pdf](./CNNP%20SKILL%204.pdf) | Full handout, namespace setup, iPerf3 output, RTT measurements, and capture workflow |

No PCAP files or standalone percentile script are stored in this folder; the handout contains the commands and captured output.

---

<div align="center">
  <sub>[← Week 03](../Week 03/README.md) · [All 24 skills](../README.md) · [Week 05 →](../Week 05/README.md) · <strong>25CS2208E</strong></sub>
</div>
