<div align="center">

# Week 06 / 24 · Skill session 6

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/CO2-BEING_THE_STACK-0377ff?style=flat-square)](../README.md)
[![State](https://img.shields.io/badge/HANDOUT_PRESENT-222b30?style=flat-square)](#evidence-state)

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

<table width="100%">
  <tr>
    <td align="center" width="20%"><strong>SESSION</strong><br/><code>06 / 24</code></td>
    <td align="center" width="25%"><strong>COURSE OUTCOME</strong><br/>CO2</td>
    <td align="center" width="25%"><strong>FILES</strong><br/>1 file</td>
    <td align="center" width="30%"><strong>REPOSITORY STATE</strong><br/>HANDOUT PRESENT</td>
  </tr>
</table>

<a id="evidence-state"></a>
> [!NOTE]
> **Evidence state:** The one-page PDF stored here contains HTTP framing output. The syllabus-aligned DNS and web-load measurements are in the Week 05 PDF.

---

## 🎯 Intended learning outcomes

The course skill focuses on tracing DNS resolution, examining recursive/cached answers and TTL behavior, and separating DNS lookup time from TCP connection, TLS handshake, time-to-first-byte, and total web-page load time.

## Session map

```mermaid
flowchart LR
A["Client or stub resolver"] --> B["Recursive resolver"]
B --> C["Root and TLD"]
C --> D["Authoritative DNS"]
D --> E["Cached answer and TTL"]
E --> F["Connect to web server"]
```
## 📁 Contents actually stored in this folder

The only file in this folder is [Skill 6.pdf](./Skill%206.pdf). Its one-page transcript contains HTTP/1.1 message-framing output rather than DNS-query or browser-load measurements.

The captured server output demonstrates:

| Request | Header bytes | Body bytes | Result |
|---|---:|---:|---|
| POST /data | 43 | 13 | Framed successfully |
| GET /first | 23 | 0 | Framed successfully |
| GET /second | 24 | 0 | Framed successfully |
| Malformed request | — | 5 bytes received when 50 expected | Content-Length mismatch |
| Malformed request | — | Incomplete/invalid body length | Content-Length mismatch |

The transcript shows valid requests receiving HTTP 200 OK responses and malformed/truncated requests receiving HTTP 400 Bad Request responses.

## 📝 Cross-lab note

The DNS-resolution, TTL, and curl timing work named by the Week 06 syllabus skill is present in the Week 05 PDF in this repository. The file currently stored here demonstrates HTTP message framing, which belongs more naturally with the Week 05 socket/HTTP topic. Both facts are recorded so that the documentation matches the actual files.

## 📁 Files

| File | Description |
|---|---|
| [Skill 6.pdf](./Skill%206.pdf) | One-page HTTP framing/server-output evidence |

No standalone server source, DNS probe script, or packet capture is stored in this folder.

---

<div align="center">
  <sub>[← Week 05](../Week 05/README.md) · [All 24 skills](../README.md) · [Week 07 →](../Week 07/README.md) · <strong>25CS2208E</strong></sub>
</div>

---

<div align="center">
  <sub>[← Week 05](../Week 05/README.md) · [All 24 skills](../README.md) · [Week 07 →](../Week 07/README.md) · <strong>25CS2208E</strong></sub>
</div>
