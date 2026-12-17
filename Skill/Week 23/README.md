# Week 23 — Playout Buffer, E-Model, and Media Bandwidth

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO6 — Predictability: Real-Time, Multicast, and QoS

## Syllabus objective

Calculate playout buffer requirements, evaluate voice and media quality using the E-model, and estimate media bandwidth requirements.

## Learning focus

- Delay and jitter in real-time media streams.
- Fixed and adaptive playout buffers.
- The trade-off between late-packet loss and added playback delay.
- Codec bitrate, packetization interval, payload size, and packet-header overhead.
- Media bandwidth at the wire rate, not only the codec payload rate.
- E-model-based assessment of voice quality under network impairment.
- End-to-end delay budgets and p50/p99 latency behavior.

## Suggested lab workflow

1. Identify the media type, codec, packetization interval, payload size, and number of concurrent streams specified by the task.
2. Calculate payload bandwidth and include IP, transport, and media-protocol overhead.
3. Record baseline one-way delay and jitter for the test path.
4. Estimate the required playout buffer from the observed delay variation and the target behavior.
5. Compare buffer settings and record late packets, buffering delay, and media interruptions where measurable.
6. Apply the E-model inputs required by the assigned task and calculate the quality estimate.
7. Compare the estimate with measured or observed quality indicators.
8. Prepare an end-to-end delay budget and identify the contribution of each path component.

## Measurements to record

| Measurement | Purpose |
|---|---|
| Codec rate and packetization interval | Establishes media payload generation |
| Header and encapsulation overhead | Converts payload rate to wire rate |
| Delay and jitter distribution | Characterizes packet arrival variation |
| Playout-buffer size | Shows buffering trade-off |
| Late/lost media packets | Indicates playback risk |
| E-model inputs and result | Documents predicted voice quality |
| End-to-end delay budget | Shows where latency is introduced |

## Expected evidence to add

- Codec/media traffic assumptions.
- Bandwidth calculation sheet.
- Delay and jitter capture or measurement output.
- Playout-buffer calculation and comparison.
- E-model inputs and calculations.
- End-to-end latency budget and quality discussion.

## Validation checklist

- [ ] Media wire rate includes protocol overhead.
- [ ] Buffer size is justified from measured or supplied jitter information.
- [ ] Added playout delay is included in the end-to-end budget.
- [ ] E-model inputs and assumptions are documented.
- [ ] Results distinguish predicted quality from directly measured quality.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 23 media traces, codec configuration, E-model calculations, or measurements have been uploaded.
