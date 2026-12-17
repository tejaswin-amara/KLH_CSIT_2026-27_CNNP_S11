# Week 11 — Slow Start, AIMD Convergence, and Buffer Sizing

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO2 — Being the Stack

## Syllabus objective

Analyze TCP slow start and AIMD congestion control, observe congestion-window convergence, and evaluate buffer-sizing effects.

## Learning focus

- TCP congestion window (cwnd) and slow-start threshold (ssthresh).
- Slow start and the transition to congestion avoidance.
- Additive increase and multiplicative decrease (AIMD).
- Congestion signals, including packet loss and duplicate acknowledgements.
- The effect of queue and buffer size on throughput, delay, and packet drops.
- How competing TCP flows share a bottleneck and approach a stable operating point.

## Suggested lab workflow

1. Build a controlled sender–router–receiver path, preferably with Linux network namespaces and veth interfaces.
2. Establish a baseline with no intentional impairment. Record RTT, throughput, and the interface/qdisc configuration.
3. Generate a long-lived TCP flow and observe its congestion window over time. Use the assigned measurement method (for example, socket TCP information, iPerf3 output, or a packet capture).
4. Introduce a defined bottleneck and, where required by the handout, controlled delay or loss.
5. Plot cwnd against time and identify slow start, congestion avoidance, and the response to congestion.
6. Repeat with different buffer limits while keeping the offered workload and bottleneck conditions controlled.
7. Compare single-flow and competing-flow behavior when required by the lab instructions.

## Measurements to record

| Measurement | Why it matters |
|---|---|
| cwnd and ssthresh over time | Shows TCP's congestion-control phases |
| RTT distribution | Shows queueing and path-delay changes |
| Sender/receiver throughput | Shows achieved goodput |
| Retransmissions and packet drops | Identifies congestion signals |
| Queue occupancy/backlog | Shows how much data accumulates |
| Buffer limit | Allows comparison of delay, drops, and utilization |

## Expected evidence to add

- The assigned Week 11 handout or task sheet.
- Topology/configuration notes and commands.
- Packet capture or TCP-state/cwnd logs.
- Buffer-sweep results in CSV or a table.
- cwnd-versus-time and buffer-versus-delay plots.
- A short comparison explaining the observed AIMD behavior.

## Validation checklist

- [ ] Baseline and impaired runs use documented, repeatable settings.
- [ ] Slow-start and congestion-avoidance phases are identified from evidence.
- [ ] Congestion events are correlated with cwnd changes.
- [ ] Buffer-size comparisons include both latency and loss, not throughput alone.
- [ ] Results include units, test duration, and the workload used.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 11 lab handout, scripts, captures, and measured results have not yet been added.
