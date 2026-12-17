<div align="center">

# Week 10 / 24 · Skill session 10

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/VALIDATION_INCOMPLETE-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>10 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>1 file</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>VALIDATION INCOMPLETE</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The handout describes RTO and loss-recovery logic, but the namespace/capture steps fail and the expected PCAP is not present.

---

## 🎯 Objective

Study TCP retransmission timeout estimation and recovery from packet loss. The handout outlines an RTT estimator, exponential timeout backoff, duplicate-ACK detection, fast retransmit, and NewReno-style recovery.

## Session map

```mermaid
flowchart LR
A["RTT sample"] --> B["SRTT and RTTVAR"]
B --> C["Calculate RTO"]
C --> D["Timeout and backoff"]
A --> E["Duplicate ACKs"]
E --> F["Fast retransmit and recovery"]
```
## ⏱️ RTO estimator

The submitted Python example maintains smoothed RTT (SRTT), RTT variation (RTTVAR), and the retransmission timeout (RTO). It uses the following parameters:

| Parameter | Value |
|---|---:|
| α (RTT smoothing) | 1/8 |
| β (RTT variation smoothing) | 1/4 |
| K | 4 |
| Minimum RTO in the example | 0.2 s |
| Maximum RTO in the example | 60 s |
| Clock granularity G | 0.001 s |

The example computes the timeout using:

**RTO = SRTT + max(G, K × RTTVAR)**

It also doubles the RTO after a timeout, subject to the configured maximum. The handout emphasizes updating RTTVAR using the previous SRTT before updating SRTT.

## 🔄 Loss-recovery outline

The ACK-processing fragment describes:

- Sampling RTT only for segments that have not been retransmitted (Karn's algorithm).
- Counting duplicate ACKs.
- Triggering fast retransmit after three duplicate ACKs.
- Updating ssthresh and cwnd.
- Entering and leaving a NewReno-style fast-recovery state based on partial and full ACKs.
- Retransmitting the first unacknowledged segment and sending data allowed by the congestion window.

## 🧪 Intended validation

The handout attempts to collect a TCP trace and count:

- TCP retransmissions.
- Fast retransmissions.
- Spurious retransmissions.
- Duplicate ACKs.

It uses TShark display filters such as `tcp.analysis.retransmission`, `tcp.analysis.fast_retransmission`, `tcp.analysis.spurious_retransmission`, and `tcp.analysis.duplicate_ack`.

## 🚧 Validation status

The transcript shows the packet-capture command failing because the specified network namespace does not exist, followed by TShark errors because the expected PCAP file was not created. The code fragments also show shell syntax errors from entering Python directly at the shell prompt. Consequently, the handout documents the intended estimator and recovery logic, but this folder does not contain evidence of a completed packet-loss test or interoperability run.

## 📁 Files

| File | Description |
|---|---|
| [SKILL 10.pdf](./SKILL%2010.pdf) | Handout with RTO estimation, ACK/loss-recovery fragments, and attempted capture analysis |

No standalone Python source, pytest suite, network-emulation script, or PCAP file is stored in this folder.

---

<div align="center">
  <sub>[← Week 09](../Week 09/README.md) · [All 24 skills](../README.md) · [Week 11 →](../Week 11/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 09](../Week 09/README.md) · [All 24 skills](../README.md) · [Week 11 →](../Week 11/README.md) · <strong>25CS2208E</strong></sub>
</div>
