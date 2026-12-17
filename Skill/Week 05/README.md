<div align="center">

# Week 05 / 24 · Skill session 5

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/HANDOUT_PRESENT-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>05 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>1 file</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>HANDOUT PRESENT</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The PDF contains the socket/backlog exercise and additional DNS-resolution and web-load timing material.

---

## 🎯 Objective

Explore TCP socket setup and the listen backlog, observe the effect of delaying accept(), and exchange simple HTTP requests between isolated client and server namespaces. The supplied handout also contains DNS-resolution and web-load timing experiments; see the cross-lab note below.

## Session map

```mermaid
flowchart LR
A["Client SYN"] --> B["Listen backlog"]
B --> C["Delayed accept"]
C --> D["Socket handler"]
D --> E["HTTP request framing"]
E --> F["HTTP response"]
```
## Socket and backlog experiment

The handout builds a client/server veth topology using the 192.168.10.0/24 network. A Python TCP server listens on 192.168.10.1:8080 with:

- Listen backlog: 2
- Delayed accept: 1 second
- Four concurrent client requests generated with netcat

The shown client requests receive HTTP/1.1 200 OK responses. The exercise is intended to connect the listen queue, delayed application acceptance, concurrent connection attempts, and the output of `ss`.

## DNS and web-load material also present in this handout

The same PDF includes:

- DNS lookup and cache/TTL observations using `dig`.
- A DNS trace using `dig +trace`.
- Direct resolver queries to 1.1.1.1 and query-time output.
- `curl -w` measurements for DNS lookup, TCP connect, TLS handshake, time to first byte, total time, and HTTP status.
- A Python DNS TTL probe that repeats an A-record lookup at a fixed interval.

Example curl timings in the handout vary between runs (including total times around 0.72 s, 1.22 s, and 2.19 s). These are illustrative measurements, not fixed service performance.

## Cross-lab note

The supplied syllabus separates Skill 5 (socket/backlog/HTTP framing) from Skill 6 (DNS resolution/web-page load). The current Week 05 PDF contains both backlog work and DNS/web-load measurements, while the one-page PDF stored in Week 06 contains HTTP framing output. The files are left in their current folders; this README records the actual contents rather than silently relabelling them.

## 📁 Files

| File | Description |
|---|---|
| [Skill 5.pdf](./Skill%205.pdf) | Socket backlog experiment, concurrent clients, DNS queries, TTL observations, and curl timing output |

The Python server and DNS probe appear as code in the PDF transcript; separate .py source files and packet captures are not present in this folder.

---

<div align="center">
  <sub>[← Week 04](../Week 04/README.md) · [All 24 skills](../README.md) · [Week 06 →](../Week 06/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 04](../Week 04/README.md) · [All 24 skills](../README.md) · [Week 06 →](../Week 06/README.md) · <strong>25CS2208E</strong></sub>
</div>
