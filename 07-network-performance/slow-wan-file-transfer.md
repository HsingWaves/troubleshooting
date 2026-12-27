# Slow WAN File Transfer — TCP Window and Buffer Limitations

## Problem description

During a migration from IBM Cloud Frankfurt to Azure Paris, file transfers reached only **10–15 Mbps** through an Amsterdam data center. WinSCP, rsync and Windows file transfer tools were all slow. Network latency and utilization appeared normal.

## Network topology

```mermaid
flowchart LR
    F["IBM Cloud Frankfurt"] -->|5 Gbps| D["Amsterdam data center"]
    D -->|1 Gbps| P["Azure Paris"]
```

The slower connection set a nominal 1 Gbps ceiling. Actual file throughput also depended on transport behavior, competing traffic and endpoint performance.

## Troubleshooting steps

1. **Check the path.** Utilization and latency appeared normal. During a repeat transfer, also inspect both ends for interface errors, queue drops and short congestion bursts that averages can hide.
2. **Compare applications.** Similar results across three tools suggested a shared constraint. Storage, CPU and TCP behavior remained candidates.
3. **Test independently with iPerf3.** A memory-to-memory TCP test removes file reads, writes and file transfer protocol overhead from the measurement.
4. **Change the socket buffer request.** With `-w 24M`, iPerf3 reached approximately **600–700 Mbps**. The default-buffer iPerf3 result was not recorded, so the file copy rate cannot serve as its baseline.

## Diagnostic commands

For a repeatable comparison, start the server in Paris and run the client tests from Frankfurt. Replace `SERVER_IP` with the server address.

```bash
# Paris
iperf3 -s
```

```bash
# Frankfurt
iperf3 -c SERVER_IP
iperf3 -c SERVER_IP -w 24M
iperf3 -c SERVER_IP -P 4
```

The third command is an optional four-stream comparison. Record aggregate throughput, retransmissions and CPU load. Check for buffer-limit warnings. [iPerf3's window option](https://software.es.net/iperf/invoking.html) requests send and receive socket buffers on both test endpoints. The OS may limit the request. **Other applications retain their own settings.**

On Windows, inspect receive window auto-tuning with `netsh interface tcp show global`. To verify TCP Window Scaling for a connection, inspect both SYN packets in a new capture, including the SYN-ACK.

## Root cause analysis

TCP's sliding window lets the sender transmit more data as acknowledgments arrive. Outstanding data is limited by the smaller of the receiver's advertised window (**rwnd**) and the sender's congestion window (**cwnd**). Socket buffers influence how much data the endpoints can queue. A requested buffer size does not establish either window's actual value.

The bandwidth-delay product (BDP) estimates the data needed in flight to fill a path.

**Hypothetical example.** At 1 Gbps and a 20 ms round-trip time, the BDP is 1,000,000,000 × 0.020 ÷ 8 = 2,500,000 bytes. At that RTT, a 32 KiB effective window would limit a single flow to roughly 13 Mbps. Neither value was measured during this migration.

**Suspected cause.** TCP or application flow control may have restricted throughput. No packet capture confirmed the limiting mechanism. Compare advertised windows, bytes in flight and retransmissions with sender-side congestion window telemetry to distinguish these possibilities.

## Resolution

The migration switched to IBM Aspera. Its [FASP protocol](https://www.ibm.com/downloads/documents/us-en/10a99803cbafdc4f#page=5) uses UDP for data transport and implements reliability and rate control above UDP. File throughput reached approximately **600–700 Mbps**.

Aspera worked, but its cost advantage was unproven. Alternatives to evaluate include application buffer tuning, TCP Window Scaling, Windows receive window auto-tuning, OS socket buffer limits, parallel TCP streams and alternative congestion control algorithms. Compare cost and performance using the same files and path.

## Key takeaways

- Compare file transfers and synthetic tests separately. Each exercises different parts of the system.
- Use measured RTT and target bandwidth to estimate BDP before tuning buffers.
- Verify changes with the actual migration workload.

## Interview questions and answers

1. **Why can utilization stay low during a slow transfer?** A window-limited sender may wait for acknowledgments while link capacity sits idle.
2. **Does a faster four-stream test prove a small receive window?** No. Multiple streams also have independent congestion windows.
3. **Why did iPerf3 tuning leave WinSCP unchanged?** The buffer request applied only to iPerf3 sockets.
4. **How can UDP-based transfers be reliable?** FASP tracks delivery and retransmits missing data.
