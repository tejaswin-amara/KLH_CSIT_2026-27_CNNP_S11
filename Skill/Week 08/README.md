# Week 08 — Level-Triggered and Edge-Triggered I/O, and Backpressure

**Course:** Computer Networks and Network Programming (25CS2208E)  
**Skill:** Level-Triggered and Edge-Triggered I/O, and Backpressure

## Objective

Understand the difference between level-triggered (LT) and edge-triggered (ET) readiness notification with Linux epoll. Examine non-blocking sockets, correct event draining, and backpressure so a slow consumer does not cause unbounded queued output or stalled connections.

## Concepts shown in the handout

- Registering file descriptors with epoll using EPOLLIN and EPOLLET.
- Setting sockets to O_NONBLOCK.
- Draining reads until EAGAIN in edge-triggered mode.
- Handling EOF, EINTR, and real read errors.
- Managing input/output interest using high and low watermarks.
- Enabling EPOLLOUT only when data is pending.
- Diagnosing a case where a small request succeeds but a larger transfer stalls or is truncated.

The handout uses a high watermark of 256 KiB and a low watermark of 64 KiB as an example. When pending output crosses the high watermark, input is paused; input is resumed after the pending output falls below the low watermark.

## Validation status

The PDF contains implementation snippets and diagnostic commands, but the execution transcript does not show a successful server build or test run. It records attempts to launch `./server` that fail because the executable is missing, and the subsequent process/FD inspection finds no server process. Therefore, the LT/ET and backpressure logic is documented as the intended implementation approach, not as a verified working server in this repository.

## Diagnostic approach

1. Build and run the server binary before invoking client tests.
2. Compare LT and ET behavior with non-blocking sockets.
3. In ET mode, continue reading until EAGAIN rather than assuming one readiness event means one complete read.
4. Test small and large payloads; compare bytes sent and received.
5. Inspect epoll_wait/epoll_ctl, read/write, and accept calls with strace.
6. Inspect socket queues with ss and open descriptors under /proc for stalled reads or leaks.

## Files

| File | Description |
|---|---|
| [SKILL 8.pdf](./SKILL%208.pdf) | Handout, code fragments, failure reproduction, and diagnostic transcript |

No source file, compiled server executable, test harness, or packet capture is stored in this folder.
