# Week 01 — Encapsulation Builder

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Skill:** Encapsulation Builder

## Objective

Inspect packet headers across the protocol stack and understand how encapsulation adds overhead to application data. The exercise uses live traffic and saved captures to identify Ethernet, IP, and transport-layer fields and compare TCP, UDP, and ICMP traffic.

## Concepts

- Encapsulation and protocol data units across Layers 2–4.
- Ethernet II, IPv4, TCP, UDP, and ICMP header fields.
- Header overhead versus application payload.
- Wireshark display filters and packet dissection.

Typical header sizes used in the lab:

| Header | Typical size |
|---|---:|
| Ethernet II | 14 bytes |
| IPv4 without options | 20 bytes |
| TCP without options | 20 bytes |
| UDP | 8 bytes |

TCP options can increase the TCP header size. The values above are reference sizes, not the size of every captured packet.

## Workflow

1. Install Wireshark/TShark and traffic-generation utilities.
2. Inspect available interfaces with `ip -br link` and `sudo tshark -D`.
3. Generate sample traffic:
   - HTTPS request with curl for TCP/TLS traffic.
   - DNS lookup for UDP traffic.
   - Ping for ICMP traffic.
4. Open the supplied packet capture in Wireshark and inspect individual frames.
5. Apply display filters and compare header fields and payload lengths.

Useful Wireshark/TShark display filters:

| Filter | Purpose |
|---|---|
| `tcp` | TCP packets |
| `udp` | UDP packets, including DNS over UDP |
| `icmp` | ICMP packets |
| `tcp.len > 0` | TCP segments carrying payload |

## Files

| File | Description |
|---|---|
| [CNNP_Skill1.pdf](./CNNP_Skill1.pdf) | Skill 1 handout and execution evidence |
| [Skill 1.pdf](./Skill%201.pdf) | Packet-list and protocol-dissection evidence |
| [test1.pcapng](./test1.pcapng) | Saved packet capture for inspection |

## Evidence and limitations

The handout records an interface-selection/capture attempt that failed with a permission error, followed by a missing output-file error. The saved `test1.pcapng` and the separate packet-dissection PDF are present in this folder and can be inspected independently. Do not interpret the failed capture command as proof that the handout successfully generated that saved PCAPNG file.

## Expected outcome

Be able to identify the protocol stack in a captured frame, locate the relevant headers, distinguish TCP/UDP/ICMP traffic, and explain how header bytes reduce the fraction of a frame available for application payload.
