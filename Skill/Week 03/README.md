<div align="center">

# Week 03 · Queueing Curve, Little’s Law, and Buffer Analysis

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO1-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/PARTIAL_VALIDATION-d97706?style=flat-square)](#repository-status)

<sub>The Network as a Measured System · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · PARTIAL VALIDATION:** The handout, topology script, captures, and graph are present. The buffer sweep and numerical Little’s Law validation are explicitly unverified in the handout.

---

## 🎯 Objective

Create a routed sender–router–receiver topology with a rate-limited bottleneck. Increase offered traffic to identify the queueing-curve knee, observe packet loss and delay, and relate average queue occupancy to arrival rate and waiting time using Little’s Law.

## 🗺️ Topology and bottleneck

The included script creates three namespaces (sender, router, receiver), connects them with veth pairs, assigns IPv4 addresses, enables forwarding, and applies a token-bucket filter to router interface eth1.

| Setting | Value |
|---|---|
| Bottleneck rate | 5 Mbit/s |
| TBF burst | 32 KB |
| TBF limit | 64 KB |
| Sender address | 192.168.10.2/24 |
| Router addresses | 192.168.10.1/24 and 192.168.20.1/24 |
| Receiver address | 192.168.20.2/24 |

The shell script prepares the topology and qdisc. The traffic tests and measurements are documented in the handout; the script itself does not run the full measurement matrix.

## 🧠 Main concepts

- Offered load versus received throughput.
- Queueing delay and packet loss as a bottleneck approaches saturation.
- The knee point of a throughput/delay curve.
- Token-bucket rate limiting with Linux TBF.
- Little’s Law: **L = λ × W**, where L is average items in the system, λ is arrival rate, and W is average time in the system.
- Buffer size, queue occupancy, packet drops, and bufferbloat.

## Reported queueing observations

The handout identifies a bottleneck around 5 Mbit/s:

- Below 5 Mbit/s, the receiver obtains the offered UDP traffic in the reported tests.
- At 5 Mbit/s, packet loss begins (approximately 2.9% in the handout's reported run).
- Above the bottleneck, received throughput remains around 4.83 Mbit/s while loss increases (approximately 31% and 51% in the higher-load tests).

These are observations from the submitted run, not universal performance values. Results will change with the host, kernel, qdisc settings, and test duration.

## 🚧 Validation status

The handout explicitly states that the buffer-limit results for 16 KB, 64 KB, and 256 KB are not verified. It also states that the backlog, loaded waiting-time value, and measured average queue length needed to validate Little’s Law are not verified in the submitted evidence. Therefore, this README does not claim that the buffer sweep or numerical Little’s Law validation was completed successfully.

## 📁 Files

| File | Description |
|---|---|
| [CNNP_Skill3.pdf](./CNNP_Skill3.pdf) | Handout and experimental observations |
| [skill3_queueing_littles_law.sh](./skill3_queueing_littles_law.sh) | Creates the namespaces, veth links, routes, and 5 Mbit/s TBF bottleneck |
| [Queueing_Little_Law_Buffer_Analysis.pcapng](./Queueing_Little_Law_Buffer_Analysis.pcapng) | Router-side capture used in the analysis |
| [littles_law.pcapng](./littles_law.pcapng) | Packet capture associated with arrival-rate analysis |
| [queueing_curve.png](./queueing_curve.png) | Queueing-curve plot |

## ▶️ Running the topology script

Review the script first, then run it in a disposable Ubuntu/WSL2 lab environment:

```bash
sudo bash ./skill3_queueing_littles_law.sh
```

It creates fixed namespace and interface names. If those names already exist, inspect and clean up the previous lab state before running it again. Stop traffic/capture processes and remove only the namespaces created by this exercise when finished.

---

<div align="center">
  <sub>[← Week 02](../Week 02/README.md) · [All 24 skills](../README.md) · [Week 04 →](../Week 04/README.md) · <strong>25CS2208E</strong></sub>
</div>
