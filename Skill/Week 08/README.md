<div align="center">

# Week 08 / 24 · Skill session 8

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/VALIDATION_INCOMPLETE-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>08 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>1 file</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>VALIDATION INCOMPLETE</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The handout contains implementation fragments and diagnostic attempts, but the server executable is missing and a successful build/test run is not evidenced.

---

## 🎯 Objective

Understand the difference between level-triggered (LT) and edge-triggered (ET) readiness notification with Linux epoll. Examine non-blocking sockets, correct event draining, and backpressure so a slow consumer does not cause unbounded queued output or stalled connections.

## Session map

```mermaid
flowchart LR
A["Readiness event"] --> B["Non-blocking I/O"]
B --> C["Drain until EAGAIN"]
C --> D["Bounded output queue"]
D --> E["High watermark: pause input"]
E --> F["Low watermark: resume input"]
```
## Concepts shown in the handout

- Registering file descriptors with epoll using EPOLLIN and EPOLLET.
- Setting sockets to O_NONBLOCK.
- Draining reads until EAGAIN in edge-triggered mode.
- Handling EOF, EINTR, and real read errors.
- Managing input/output interest using high and low watermarks.
- Enabling EPOLLOUT only when data is pending.
- Diagnosing a case where a small request succeeds but a larger transfer stalls or is truncated.

The handout uses a high watermark of 256 KiB and a low watermark of 64 KiB as an example. When pending output crosses the high watermark, input is paused; input is resumed after the pending output falls below the low watermark.

## 🚧 Validation status

The PDF contains implementation snippets and diagnostic commands, but the execution transcript does not show a successful server build or test run. It records attempts to launch `./server` that fail because the executable is missing, and the subsequent process/FD inspection finds no server process. Therefore, the LT/ET and backpressure logic is documented as the intended implementation approach, not as a verified working server in this repository.

## 🔎 Diagnostic approach

1. Build and run the server binary before invoking client tests.
2. Compare LT and ET behavior with non-blocking sockets.
3. In ET mode, continue reading until EAGAIN rather than assuming one readiness event means one complete read.
4. Test small and large payloads; compare bytes sent and received.
5. Inspect epoll_wait/epoll_ctl, read/write, and accept calls with strace.
6. Inspect socket queues with ss and open descriptors under /proc for stalled reads or leaks.

## 📁 Files

| File | Description |
|---|---|
| [SKILL 8.pdf](./SKILL%208.pdf) | Handout, code fragments, failure reproduction, and diagnostic transcript |

No source file, compiled server executable, test harness, or packet capture is stored in this folder.

---

<div align="center">
  <sub>[← Week 07](../Week 07/README.md) · [All 24 skills](../README.md) · [Week 09 →](../Week 09/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 07](../Week 07/README.md) · [All 24 skills](../README.md) · [Week 09 →](../Week 09/README.md) · <strong>25CS2208E</strong></sub>
</div>
