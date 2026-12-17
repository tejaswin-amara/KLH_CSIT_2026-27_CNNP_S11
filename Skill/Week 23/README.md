<div align="center">

# Week 23 / 24 · Skill session 23

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO6-REAL-TIME%2C_MULTICAST_AND_QoS-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>23 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO6</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 23 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Calculate playout buffer requirements, evaluate voice and media quality using the E-model, and estimate media bandwidth requirements.

## Session map

```mermaid
flowchart LR
A["Codec and packetization"] --> B["Media wire rate"]
C["Delay variation"] --> D["Playout buffer"]
B --> E["End-to-end delay budget"]
D --> E
E --> F["E-model quality estimate"]
```
## 🧠 Learning focus

- Delay and jitter in real-time media streams.
- Fixed and adaptive playout buffers.
- The trade-off between late-packet loss and added playback delay.
- Codec bitrate, packetization interval, payload size, and packet-header overhead.
- Media bandwidth at the wire rate, not only the codec payload rate.
- E-model-based assessment of voice quality under network impairment.
- End-to-end delay budgets and p50/p99 latency behavior.

## ⚙️ Suggested lab workflow

1. Identify the media type, codec, packetization interval, payload size, and number of concurrent streams specified by the task.
2. Calculate payload bandwidth and include IP, transport, and media-protocol overhead.
3. Record baseline one-way delay and jitter for the test path.
4. Estimate the required playout buffer from the observed delay variation and the target behavior.
5. Compare buffer settings and record late packets, buffering delay, and media interruptions where measurable.
6. Apply the E-model inputs required by the assigned task and calculate the quality estimate.
7. Compare the estimate with measured or observed quality indicators.
8. Prepare an end-to-end delay budget and identify the contribution of each path component.

## 📊 Measurements to record

| Measurement | Purpose |
|---|---|
| Codec rate and packetization interval | Establishes media payload generation |
| Header and encapsulation overhead | Converts payload rate to wire rate |
| Delay and jitter distribution | Characterizes packet arrival variation |
| Playout-buffer size | Shows buffering trade-off |
| Late/lost media packets | Indicates playback risk |
| E-model inputs and result | Documents predicted voice quality |
| End-to-end delay budget | Shows where latency is introduced |

## 📁 Expected evidence to add

- Codec/media traffic assumptions.
- Bandwidth calculation sheet.
- Delay and jitter capture or measurement output.
- Playout-buffer calculation and comparison.
- E-model inputs and calculations.
- End-to-end latency budget and quality discussion.

## ✅ Validation checklist

- [ ] Media wire rate includes protocol overhead.
- [ ] Buffer size is justified from measured or supplied jitter information.
- [ ] Added playout delay is included in the end-to-end budget.
- [ ] E-model inputs and assumptions are documented.
- [ ] Results distinguish predicted quality from directly measured quality.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 23 media traces, codec configuration, E-model calculations, or measurements have been uploaded.

---

<div align="center">
  <sub>[← Week 22](../Week 22/README.md) · [All 24 skills](../README.md) · [Week 24 →](../Week 24/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 22](../Week 22/README.md) · [All 24 skills](../README.md) · [Course overview](../../README.md) · <strong>25CS2208E</strong></sub>
</div>
