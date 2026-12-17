# Week 21 — Availability Chain, Cardinality, and Flow Sampling

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO5 — Running What You Built

## Syllabus objective

Evaluate end-to-end service availability, examine observability cardinality, and analyze the trade-offs involved in network flow sampling.

## Learning focus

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

## Suggested lab workflow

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

## Validation checklist

- [ ] Availability calculations state their assumptions.
- [ ] The end-to-end chain includes all relevant dependencies.
- [ ] High-cardinality dimensions are identified with evidence.
- [ ] Sampling ratios and observation windows are recorded.
- [ ] The analysis states what the sampling method can miss.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 21 availability data, telemetry, flow records, or calculations have been uploaded.
