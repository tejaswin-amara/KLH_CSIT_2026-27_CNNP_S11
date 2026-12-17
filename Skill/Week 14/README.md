<div align="center">

# Week 14 · DHCP Configuration and Troubleshooting

[![Course](https://img.shields.io/badge/COURSE-25CS2208E-08872b?style=flat-square)](../../README.md)
[![Outcome](https://img.shields.io/badge/OUTCOME-CO3-0377ff?style=flat-square)](../README.md)
[![Status](https://img.shields.io/badge/STATUS-PREPARATION%20SCAFFOLD-8534f3?style=flat-square)](#repository-status)

<sub>Addressing, Routing & Internetworking · 2026–2027 Even Semester</sub>

[All 24 skills](../README.md) · [Course overview](../../README.md)

</div>

---

<a id="repository-status"></a>
> [!NOTE]
> **Repository status · Preparation scaffold:** This page is based on the course handout's skill objective. No Week 14 handout, implementation, configuration, capture, or measured result has been added to this folder yet.

---

## 🎯 Syllabus objective

Configure DHCP services using the given network topology and troubleshoot an injected fault in which a client fails to obtain an IP address.

## 🧠 Learning focus

- DHCP client/server roles and the lease process.
- Discover, Offer, Request, and Acknowledge (DORA).
- Address pools, subnet masks, default gateways, lease duration, and DNS options.
- DHCP relay when the client and server are on different IP subnets.
- DHCP scope exhaustion and incorrect pool/network parameters.
- Interface, VLAN, routing, firewall, and relay-path issues that can prevent a lease from completing.
- Evidence-driven fault isolation.

## ⚙️ Suggested lab workflow

1. Recreate the assigned topology and record the client, server, router, and relay interfaces.
2. Configure the DHCP server with the correct subnet, address pool, exclusions, lease duration, gateway, and DNS settings.
3. Start the client from a known state and observe the DHCP exchange.
4. Verify the assigned address, route, resolver configuration, and lease details on the client.
5. Introduce or inspect the fault specified by the task. Do not assume the fault type before gathering evidence.
6. Capture DHCP traffic and inspect whether Discover, Offer, Request, and ACK messages are present.
7. Check server lease records and logs, relay configuration, VLAN membership, routing, and filtering.
8. Apply one corrective change, repeat the lease process, and verify connectivity to the expected destination.

## 📁 Evidence to collect

| Evidence | What it establishes |
|---|---|
| Server configuration | Scope and option values |
| DHCP packet capture | Which DORA stage succeeds or fails |
| Client address/route/resolver output | What the client actually received |
| Server logs and lease table | Whether the server processed the request |
| Before/after test results | Whether the fix restored service |

## 📁 Expected evidence to add

- Assigned topology and DHCP configuration.
- Client/server interface and address details.
- DHCP packet capture (PCAP/PCAPNG).
- Fault diagnosis with hypothesis, test, and supporting evidence.
- Corrected configuration and successful lease verification.

## ✅ Validation checklist

- [ ] The client receives an address from the intended scope.
- [ ] The subnet mask, gateway, and DNS options are correct.
- [ ] Relay behavior is tested if the topology requires it.
- [ ] The injected failure is identified from evidence.
- [ ] The fix is verified with a fresh lease and connectivity tests.

> **Repository status:** This folder is a syllabus-based README scaffold. The Week 14 topology, server configuration, injected fault, captures, and results have not yet been uploaded.

---

<div align="center">
  <sub>[← Week 13](../Week 13/README.md) · [All 24 skills](../README.md) · [Week 15 →](../Week 15/README.md) · <strong>25CS2208E</strong></sub>
</div>
