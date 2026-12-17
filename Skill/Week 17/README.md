# Week 17 — CRC and Broadcast-Storm Analysis

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Course outcome:** CO4 — Below the IP Address

## Syllabus objective

Implement and analyze CRC-based error detection and investigate Layer 2 loops and broadcast storms.

## Learning focus

### Cyclic Redundancy Check

- Treat a frame bit string as a polynomial over GF(2).
- Understand generator polynomials and modulo-2 division.
- Calculate and append a CRC remainder.
- Verify a received frame and detect errors introduced into the protected data.
- Understand the role and limits of the Ethernet Frame Check Sequence (FCS): it detects corruption; it does not correct the damaged frame.

### Layer 2 loops and broadcast storms

- Understand Ethernet flooding and MAC-address learning.
- Observe how a Layer 2 loop can circulate broadcast and unknown-unicast frames.
- Identify symptoms such as rising broadcast rates, MAC-table instability, and saturated links.
- Relate loop prevention to spanning-tree behavior, which is configured in more detail in Week 18.

## Suggested lab workflow

1. Implement CRC generation and verification using the generator polynomial specified by the task.
2. Test known input vectors and record the remainder.
3. Flip selected bits in a transmitted frame/data sample and verify that the receiver detects the corruption.
4. Build or inspect an isolated Layer 2 topology with a loop scenario.
5. Observe broadcast/unknown-unicast traffic and MAC learning behavior using switch or bridge counters and packet captures.
6. Identify the loop symptoms and record the evidence before making a corrective change.
7. Apply the lab's loop-prevention or topology correction and verify that traffic levels return to normal.

## Safety

Do not create a Layer 2 loop on a production, campus, or shared network. Any storm-generation exercise must use the isolated lab topology authorized by the instructor.

## Expected evidence to add

- CRC implementation/source and test vectors.
- Generator polynomial and worked calculation.
- Test output for valid and corrupted data.
- Layer 2 topology and MAC-table/counter snapshots.
- Packet capture or broadcast-rate measurements.
- Before/after evidence of loop containment.

## Validation checklist

- [ ] CRC output matches the chosen test vectors.
- [ ] A deliberately corrupted test frame is detected.
- [ ] The broadcast-storm symptoms are identified using measured evidence.
- [ ] The corrective action is applied only to the isolated lab.
- [ ] Post-fix counters and captures show recovery.

> **Repository status:** This folder is a syllabus-based README scaffold. No Week 17 implementation, topology, packet capture, or results have been uploaded.
