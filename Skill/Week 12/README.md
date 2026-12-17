<div align="center">

# Week 12 / 24 · Skill session 12

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>12 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 12 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Predict TCP throughput using the Mathis model, configure TLS communication, and compare theoretical predictions with measured network performance.

## Session map

```mermaid
flowchart LR
A["MSS / RTT / loss"] --> B["Mathis estimate"]
B --> C["Compare with measured goodput"]
D["TLS client"] --> E["Handshake"]
E --> F["Verify certificate and hostname"]
F --> G["ALPN and encrypted channel"]
```
## 🧠 Learning focus

### TCP throughput prediction

- Understand the Mathis TCP throughput relation and the factors that influence its estimate.
- Record the model assumptions, including segment size, round-trip time, and packet-loss probability.
- Compare the predicted throughput with measured TCP goodput.
- Explain why real measurements may differ because of congestion-control implementation, RTT variation, receiver limits, competing traffic, and other path constraints.

### TLS communication

- Configure a TLS-protected client/server connection.
- Inspect the TLS handshake and negotiated protocol parameters.
- Understand certificate-chain validation and hostname verification.
- Inspect Application-Layer Protocol Negotiation (ALPN) and TLS version selection.
- Relate connection setup and handshake time to end-to-end application latency.

## ⚙️ Suggested lab workflow

1. Document the test path, TCP segment/MSS assumptions, RTT measurement method, and loss conditions.
2. Collect a baseline TCP throughput measurement and an RTT estimate.
3. Calculate a Mathis-model throughput estimate using the exact model form and assumptions specified by the instructor.
4. Repeat the measurement under controlled delay/loss conditions and compare measured values with the estimate.
5. Configure a TLS server and connect with a validating client.
6. Inspect the certificate chain, subject name, validity, negotiated TLS version, cipher suite, and ALPN result.
7. Measure connection, TLS-handshake, and total request timing separately.
8. Test certificate rejection for an expired certificate or a hostname mismatch when required by the task.

## 📊 Measurements to record

| Measurement | Purpose |
|---|---|
| MSS/segment size, RTT, loss rate | Inputs to the throughput estimate |
| Predicted and measured throughput | Model comparison |
| TLS version and cipher suite | Negotiated security parameters |
| Certificate validation result | Confirms identity verification |
| ALPN protocol | Confirms application-protocol negotiation |
| TCP connect and TLS handshake time | Separates transport and security setup cost |

## 📁 Expected evidence to add

- Assigned handout and TLS server/client configuration.
- Model calculation sheet or script with stated assumptions.
- Throughput/RTT/loss measurements and comparison plot.
- Handshake transcript or packet capture.
- Successful validation output and negative certificate-validation tests.

## ✅ Validation checklist

- [ ] Model assumptions and units are stated.
- [ ] Predicted and measured throughput refer to the same path and test conditions.
- [ ] TLS certificate and hostname validation are enabled.
- [ ] The negotiated TLS version and ALPN result are recorded.
- [ ] Any certificate failure is explained rather than bypassed.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 12 handout, TLS configuration, packet capture, or measured result has been uploaded yet.

---

<div align="center">
  <sub>[← Week 11](../Week 11/README.md) · [All 24 skills](../README.md) · [Week 13 →](../Week 13/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 11](../Week 11/README.md) · [All 24 skills](../README.md) · [Week 13 →](../Week 13/README.md) · <strong>25CS2208E</strong></sub>
</div>
