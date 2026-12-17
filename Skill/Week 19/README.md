<div align="center">

# Week 19 / 24 · Skill session 19

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO4-BELOW_THE_IP_ADDRESS-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>19 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO4</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 19 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Calculate wireless RF link budgets, examine Modulation and Coding Scheme (MCS) rates, and analyze channel access and airtime utilization.

## Session map

```mermaid
flowchart LR
A["Transmit power and antenna gains"] --> B["Path and cable losses"]
B --> C["Received signal and link margin"]
C --> D["SNR"]
D --> E["MCS selection"]
E --> F["Airtime and goodput"]
```
## 🧠 Learning focus

### RF link budget

- Transmit power and receive power.
- Antenna gains and cable/connector losses.
- Path loss and received signal level.
- Receiver sensitivity and link margin.
- Signal-to-noise ratio (SNR) and the conditions needed for a stable link.

### MCS and airtime

- Relationship between signal conditions and modulation/coding rate.
- MCS selection and rate adaptation.
- Why a higher PHY rate does not guarantee proportionally higher application throughput.
- CSMA/CA channel contention and airtime consumption.
- Retransmissions, contention, and the hidden-node problem.

## ⚙️ Suggested lab workflow

1. Record the frequency band, channel, transmit power, antenna gains, cable losses, and distance used by the assigned task.
2. Calculate expected received power and link margin using the specified path-loss method.
3. Compare the calculation with measured or simulated RSSI/SNR.
4. Record the MCS/rate observed under different signal conditions.
5. Generate or inspect competing wireless traffic and measure airtime utilization.
6. Compare PHY rate, retransmissions, airtime, and application goodput.
7. Investigate hidden-node or contention behavior where the lab topology supports it.

## 📊 Measurements to record

| Measurement | Purpose |
|---|---|
| Frequency and channel width | Defines the RF operating conditions |
| Transmit power, antenna gain, path loss | Inputs to the link budget |
| Received power and link margin | Indicates received-signal headroom |
| RSSI and SNR | Relates signal conditions to MCS selection |
| MCS/PHY rate | Records the selected transmission mode |
| Airtime, retries, goodput | Shows channel-access efficiency |

## 📁 Expected evidence to add

- RF link-budget calculation sheet.
- Topology or site-layout sketch.
- Measured/simulated RSSI and SNR output.
- MCS ladder or rate table.
- Airtime and retry measurements.
- Analysis of contention or hidden-node behavior.

## ✅ Validation checklist

- [ ] All link-budget quantities use consistent units.
- [ ] Antenna and cable losses are included.
- [ ] Calculated and measured values are compared.
- [ ] MCS changes are related to signal conditions.
- [ ] Airtime is distinguished from raw PHY rate and application goodput.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 19 RF measurements, calculations, wireless captures, or results have been uploaded.

---

<div align="center">
  <sub>[← Week 18](../Week 18/README.md) · [All 24 skills](../README.md) · [Week 20 →](../Week 20/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 18](../Week 18/README.md) · [All 24 skills](../README.md) · [Week 20 →](../Week 20/README.md) · <strong>25CS2208E</strong></sub>
</div>
