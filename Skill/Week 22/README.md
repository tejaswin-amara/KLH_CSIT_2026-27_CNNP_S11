<div align="center">

# Week 22 / 24 · Skill session 22

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO5-RUNNING_WHAT_YOU_BUILT-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/README_SCAFFOLD-8534f3?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>22 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO5</td>
    <td align="center" width="25%"><strong>LAB FILES</strong><br/>0 uploaded</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>Preparation scaffold</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** This is a syllabus-based preparation scaffold. The Week 22 handout, implementation, configuration, packet capture, and measured results have not yet been added to this folder.

---

## 🎯 Syllabus objective

Configure and analyze packet-filtering policies, implement token-bucket rate limiting, evaluate tunnel overhead, and troubleshoot the remaining injected network faults.

## Session map

```mermaid
flowchart LR
A["Packet"] --> B["Ordered ACL rules"]
B --> C["Allow or deny"]
D["Traffic"] --> E["Token bucket"]
E --> F["Rate and burst"]
G["Tunnel headers"] --> H["Inner MTU"]
H --> I["Boundary and fault tests"]
```
## 🧠 Learning focus

- Packet-filtering rules and ordered policy evaluation.
- Stateful firewall behavior and connection tracking.
- ACL direction, interface placement, and default policy.
- Token-bucket parameters: token rate, bucket capacity, and permitted burst.
- Difference between rate limiting, policing, and shaping.
- Tunnel encapsulation overhead and effective inner MTU.
- VPN/overlay packet sizing and path-MTU issues.
- Structured troubleshooting of faults that affect reachability or performance.

The broader CO5 course outcome emphasizes falsifiable hypotheses, evidence-based fault isolation, one-change fixes, rollback, and verification. Use that process for the injected faults in this skill.

## ⚙️ Suggested lab workflow

1. Document the topology, interfaces, trusted/untrusted zones, and expected traffic flows.
2. Write the required filtering policy as an explicit rule table before applying it.
3. Configure the ACL/firewall rules and verify both allowed and denied traffic.
4. Implement the specified token bucket. Record rate, burst capacity, and the test traffic pattern.
5. Measure throughput and burst behavior under the configured limit.
6. Calculate tunnel overhead and the resulting maximum inner packet size.
7. Test packet sizes around the MTU boundary and inspect drops, fragmentation, or packet-too-big messages.
8. Diagnose the injected faults using hypothesis → test → evidence → fix → verify.
9. Record the blast radius and a rollback procedure for each configuration change.

## Evidence to add

- Topology and traffic-policy matrix.
- Ordered ACL/firewall configuration and counter output.
- Allowed/denied traffic test results.
- Token-bucket configuration and rate/burst measurements.
- Tunnel overhead calculation and MTU-boundary tests.
- Fault log with hypotheses, evidence, fix, rollback, and verification.

## ✅ Validation checklist

- [ ] Required traffic is allowed and prohibited traffic is denied.
- [ ] Rule order and stateful behavior are explained.
- [ ] Token rate and burst behavior are measured.
- [ ] Tunnel overhead is included in the inner-MTU calculation.
- [ ] Injected faults are resolved with one controlled change at a time.
- [ ] Service is re-tested after the fix and rollback is documented.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 22 filtering rules, rate-limiting configuration, tunnel setup, fault evidence, or results have been uploaded.

---

<div align="center">
  <sub>[← Week 21](../Week 21/README.md) · [All 24 skills](../README.md) · [Week 23 →](../Week 23/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 21](../Week 21/README.md) · [All 24 skills](../README.md) · [Course overview](../../README.md) · <strong>25CS2208E</strong></sub>
</div>
