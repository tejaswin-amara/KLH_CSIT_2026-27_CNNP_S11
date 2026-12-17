<div align="center">

# Week 21 · Availability Chain, Cardinality, and Flow Sampling

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO5-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/STATUS-PREPARATION%20SCAFFOLD-8534f3?style=flat-square)](#repository-status)

<sub>Running What You Built · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · Preparation scaffold:** This page is based on the course handout's skill objective. No Week 21 handout, implementation, configuration, capture, or measured result has been added to this folder yet.

---

## 🎯 Syllabus objective

Evaluate end-to-end service availability, examine observability cardinality, and analyze the trade-offs involved in network flow sampling.

## 🧠 Learning focus

### Availability chain

- Identify the network and service components on the end-to-end request path.
- Understand how dependencies affect the availability of the complete service.
- Calculate availability from component-level measurements, stating any assumptions about independence and redundancy.
- Translate downtime or failure probability into an availability figure.

### Observability cardinality

- Understand how labels and dimensions create time-series or event cardinality.
- Identify high-cardinality attributes such as unbounded identifiers.
- Evaluate the cost of excessive cardinality for storage, query performance, and operational visibility.

### Flow sampling

- Understand what flow telemetry records and how sampling reduces collection volume.
- Compare visibility, data volume, and the probability of missing short-lived or low-volume traffic.
- Explain the trade-offs between full collection and sampled flow data.

## ⚙️ Suggested lab workflow

1. Draw the end-to-end service dependency chain and identify each component's availability source.
2. Calculate the end-to-end availability using the formula/assumptions specified by the task. State whether components are treated as independent and whether redundancy is included.
3. Create a small telemetry example with controlled labels and compare low- versus high-cardinality dimensions.
4. Inspect the effect of unbounded labels on series count and query/collection overhead.
5. Collect or simulate flow records at more than one sampling rate.
6. Compare record volume with the visibility of short-lived, low-volume, or rare flows.
7. Recommend a sampling strategy appropriate to the monitoring objective.

## Evidence to add

- Dependency/availability diagram and calculations.
- Component availability inputs and assumptions.
- Cardinality counts before and after label changes.
- Flow-sampling configuration and record counts.
- Comparison of visibility, data volume, and limitations.

## ✅ Validation checklist

- [ ] Availability calculations state their assumptions.
- [ ] The end-to-end chain includes all relevant dependencies.
- [ ] High-cardinality dimensions are identified with evidence.
- [ ] Sampling ratios and observation windows are recorded.
- [ ] The analysis states what the sampling method can miss.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 21 availability data, telemetry, flow records, or calculations have been uploaded.

---

<div align="center">
  <sub>[← Week 20](../Week 20/README.md) · [All 24 skills](../README.md) · [Week 22 →](../Week 22/README.md) · <strong>25CS2208E</strong></sub>
</div>
