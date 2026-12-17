<div align="center">

# Week 07 / 24 · Skill session 7

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/MEASUREMENTS_PRESENT-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>07 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>9 files</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>MEASUREMENTS PRESENT</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The folder contains a PDF, three run logs, three CSV files, a three-run summary, and a supporting image. Results are specific to the recorded workload.

---

## 🎯 Objective

Compare four TCP server concurrency models under the same echo workload and evaluate throughput, latency, CPU cost, process/thread count, and memory consumption as the number of concurrent connections increases.

## Session map

```mermaid
flowchart LR
A["Same echo workload"] --> B["fork"]
A --> C["Thread per connection"]
A --> D["select"]
A --> E["epoll"]
B --> F["Memory / CPU / P99"]
C --> F
D --> F
E --> F
```
## ⚙️ Models and workload

The submitted runs compare:

- **fork** — one child process per connection.
- **thread** — one thread per connection.
- **select** — readiness polling with select().
- **epoll** — Linux epoll-based readiness notification.

The workload uses 100 64-byte echo operations per connection, a 50 ms think time, and connection counts of 50, 200, and 500. Three runs are included, with averages reported separately.

## 📊 Three-run averages

| Connections | Model | PSS (MB) | Throughput (req/s) | P99 latency (ms) | CPU (ms/req) |
|---:|---|---:|---:|---:|---:|
| 50 | epoll | 9.19 | 954.03 | 1.92 | 0.02 |
| 50 | fork | 39.13 | 938.93 | 2.85 | 0.05 |
| 50 | select | 9.18 | 963.07 | 1.58 | 0.03 |
| 50 | thread | 10.21 | 942.27 | 2.60 | 0.04 |
| 200 | epoll | 9.20 | 3702.10 | 4.00 | 0.01 |
| 200 | fork | 120.25 | 3684.20 | 3.96 | 0.04 |
| 200 | select | 9.22 | 3800.03 | 2.72 | 0.02 |
| 200 | thread | 13.24 | 3684.67 | 4.61 | 0.05 |
| 500 | epoll | 9.24 | 9110.60 | 6.17 | 0.01 |
| 500 | fork | 286.62 | 8922.27 | 7.36 | 0.04 |
| 500 | select | 9.25 | 9497.83 | 3.10 | 0.03 |
| 500 | thread | 19.49 | 9049.40 | 6.32 | 0.05 |

At 500 connections, the three-run average shows select with the highest throughput in this specific workload, while epoll has the lowest reported CPU time per request. Fork uses substantially more PSS than the other models. The results should be interpreted across all metrics rather than selecting a model from throughput alone.

## 📁 Files

| File | Description |
|---|---|
| [Skill 7.pdf](./Skill%207.pdf) | Lab handout and comparison tables |
| [averages.txt](./averages.txt) | Three-run summary |
| [output_run1.txt](./output_run1.txt) | Detailed output from run 1 |
| [output_run2.txt](./output_run2.txt) | Detailed output from run 2 |
| [output_run3.txt](./output_run3.txt) | Detailed output from run 3 |
| [results_run1.csv](./results_run1.csv) | Machine-readable metrics from run 1 |
| [results_run2.csv](./results_run2.csv) | Machine-readable metrics from run 2 |
| [results_run3.csv](./results_run3.csv) | Machine-readable metrics from run 3 |
| [image_2026-12-11_092810851.png](./image_2026-12-11_092810851.png) | Supporting run image |

## 📈 Reproduction and interpretation

The CSV files are the preferred source for recalculating metrics. When comparing models, keep the workload, connection count, machine conditions, and measurement method fixed. PSS is used in the report as the fairer process-memory comparison when memory pages are shared.

---

<div align="center">
  <sub>[← Week 06](../Week 06/README.md) · [All 24 skills](../README.md) · [Week 08 →](../Week 08/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 06](../Week 06/README.md) · [All 24 skills](../README.md) · [Week 08 →](../Week 08/README.md) · <strong>25CS2208E</strong></sub>
</div>
