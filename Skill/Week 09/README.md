<div align="center">

# Week 09 / 24 · Skill session 9

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/VALIDATION_INCOMPLETE-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>09 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>1 file</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>VALIDATION INCOMPLETE</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The handout describes reassembly tests and capture comparison, but the transcript contains command errors and the referenced capture is not stored here.

---

## 🎯 Objective

Inspect TCP connection teardown states and design a bounded byte-stream reassembler that can handle out-of-order segments, duplicates, overlaps, and the TCP sequence-number space. The handout also describes a packet-capture-based comparison against the byte stream sent by an application.

## Session map

```mermaid
flowchart LR
A["TCP segment and sequence"] --> B["Unwrap sequence space"]
B --> C["Order buffered ranges"]
C --> D["Wait for missing bytes"]
D --> E["Emit contiguous stream"]
```
## Concepts and implementation outline

### TCP state transitions

The handout uses a local client/server socket example to inspect close behavior:

- After the client sends FIN and closes its sending side, the client can enter FIN_WAIT_2 while the server is in CLOSE_WAIT.
- After the server closes and sends FIN, the client enters TIME_WAIT for the required final-close period.

The exact state observed depends on which endpoint initiates close and when the sockets are inspected.

### Sequence numbers and reassembly

The Reassembler example in the handout maintains:

- A bounded receive capacity and the next contiguous byte expected.
- An application-consumed offset and an output buffer.
- A sorted list of non-overlapping buffered segments.
- An optional end-of-file sequence position.
- Merge logic for overlapping segments; the shown policy keeps already-buffered bytes on overlap.
- Delivery only when missing earlier bytes have arrived.

The transcript also outlines sequence-number unwrapping around the 32-bit TCP sequence space. The SYN consumes one sequence number, so payload offsets are calculated relative to the initial sequence number with that offset accounted for.

## Intended validation workflow

The PDF describes a randomized reassembly test with shuffled segments, duplicate segments, overlapping ranges, varied segment sizes, and an assertion that reconstructed bytes match the original data. It then attempts to:

1. Introduce delay, jitter, reordering, duplication, and loss with `tc netem`.
2. Capture a TCP transfer with tcpdump.
3. Read the capture with Scapy.
4. Reassemble the observed TCP payload.
5. Compare SHA-256 hashes of the reassembled stream and the original file.

## 🚧 Validation status

The handout transcript contains Python fragments entered into a shell and shows syntax/command errors. It also shows the packet-analysis stage referring to a capture path that is not included in this folder. The randomized assertions and packet-capture hash comparison should therefore be treated as intended validation steps, not confirmed successful results.

## 📁 Files

| File | Description |
|---|---|
| [SKILL 9.pdf](./SKILL%209.pdf) | Handout with TCP state observations, reassembly logic, impairment commands, and attempted validation |

No standalone Python implementation, test module, original payload file, or PCAP capture is stored in this folder.

---

<div align="center">
  <sub>[← Week 08](../Week 08/README.md) · [All 24 skills](../README.md) · [Week 10 →](../Week 10/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 08](../Week 08/README.md) · [All 24 skills](../README.md) · [Week 10 →](../Week 10/README.md) · <strong>25CS2208E</strong></sub>
</div>
