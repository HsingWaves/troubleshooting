````
# Network Troubleshooting

![Network Engineering](https://img.shields.io/badge/Network-Engineering-blue)
![CCNP/IE](https://img.shields.io/badge/Cisco-CCNP%20Enterprise-049fd9)
![Linux](https://img.shields.io/badge/Linux-Networking-yellow)
![Automation](https://img.shields.io/badge/Automation-Python%20%7C%20Ansible-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

> Understand the symptom. Collect the evidence. Identify the root cause. Verify the solution.

A hands-on network troubleshooting knowledge base covering enterprise
networks, data centers, cloud infrastructure, low-latency trading
networks, and AI/HPC networking.

This repository focuses on systematic troubleshooting, packet-level
analysis, reproducible lab environments, root cause analysis (RCA),
and automated verification.

---

## Objectives

- Develop a systematic and evidence-driven troubleshooting methodology.
- Understand how network protocols behave under failure conditions.
- Reproduce realistic network incidents in isolated lab environments.
- Analyze control-plane and data-plane behavior.
- Improve packet-level analysis and performance diagnostics.
- Automate network validation and fault detection.
- Prepare for real-world network engineering challenges and interviews.

---

## Knowledge Base

| ID | Category | Key Topics |
|---|---|---|
| 00 | [Methodology](./00-methodology/) | Troubleshooting frameworks, RCA, packet walk |
| 01 | [Network Fundamentals](./01-network-fundamentals/) | ARP, DHCP, DNS, TCP, UDP, MTU, NAT |
| 02 | [Layer 2 Switching](./02-layer2-switching/) | VLAN, STP, LACP, MLAG, MAC learning |
| 03 | [Layer 3 Routing](./03-layer3-routing/) | OSPF, BGP, IS-IS, EIGRP, VRF, ECMP |
| 04 | [MPLS & WAN](./04-mpls-wan/) | MPLS, LDP, L3VPN, GRE, DMVPN, IPsec |
| 05 | [Multicast](./05-multicast/) | IGMP, PIM-SM, SSM, RPF, RP |
| 06 | [Network Security](./06-network-security/) | ACL, Firewall, AAA, 802.1X |
| 07 | [Network Performance](./07-network-performance/) | Latency, packet loss, QoS, microbursts |
| 08 | [Linux Networking](./08-linux-networking/) | Kernel, sockets, routing, NIC, namespaces |
| 09 | [Data Center](./09-data-center/) | Spine-Leaf, VXLAN, EVPN, BGP Fabric |
| 10 | [AI & HPC Networking](./10-ai-hpc-networking/) | RDMA, RoCEv2, InfiniBand, PFC, ECN, NCCL |
| 11 | [Low-Latency Networking](./11-low-latency-networking/) | Market data, PTP, DPDK, NUMA, jitter |
| 12 | [Cloud Networking](./12-cloud-networking/) | AWS, Azure, GCP, Kubernetes |
| 13 | [Network Automation](./13-network-automation/) | Python, Ansible, Nornir, NETCONF |
| 14 | [Observability](./14-observability/) | SNMP, telemetry, Prometheus, Grafana |
| 15 | [End-to-End Scenarios](./15-end-to-end-scenarios/) | Multi-layer production-style incidents |

---

## Troubleshooting Methodology

Every troubleshooting case follows a structured investigation process.

```mermaid
flowchart TD
    A[Identify the problem] --> B[Define the scope]
    B --> C[Collect evidence]
    C --> D[Establish expected behavior]
    D --> E[Develop hypotheses]
    E --> F[Test hypotheses]
    F --> G{Root cause confirmed?}
    G -->|No| C
    G -->|Yes| H[Prepare fix and rollback]
    H --> I[Implement solution]
    I --> J[Verify recovery]
    J --> K{Resolved?}
    K -->|No| L[Rollback and reassess]
    L --> C
    K -->|Yes| M[Document RCA and prevention]
```

### Core Principles

1. Understand normal behavior before investigating abnormal behavior.
2. Collect evidence before making configuration changes.
3. Separate control-plane issues from data-plane issues.
4. Follow the packet through the entire forwarding path.
5. Verify both forward and return paths.
6. Change one variable at a time whenever possible.
7. Validate assumptions with measurable evidence.
8. Always prepare a rollback plan.
9. Verify recovery from the application's perspective.
10. Document the root cause and preventive measures.

---

## Troubleshooting Approaches

| Approach | Description |
|---|---|
| Bottom-Up | Start at the physical layer and work upward |
| Top-Down | Start at the application layer and work downward |
| Divide and Conquer | Start at an intermediate layer and narrow the scope |
| Follow the Path | Trace traffic from source to destination |
| Compare and Contrast | Compare working and non-working environments |
| Baseline Analysis | Compare current behavior with historical metrics |
| Hypothesis Testing | Form and systematically validate possible explanations |

---

## Case Structure

Each troubleshooting case may contain the following components.

```text
case-name/
├── README.md
├── challenge.md
├── solution.md
├── topology/
├── configs/
│   ├── broken/
│   └── fixed/
├── evidence/
│   ├── before/
│   ├── after/
│   ├── captures/
│   └── logs/
├── tests/
└── interview.md
```

### Investigation Report

- Problem description
- Business impact
- Network topology
- Expected behavior
- Observed behavior
- Initial evidence
- Possible root causes
- Step-by-step investigation
- Root cause analysis
- Resolution
- Verification
- Rollback plan
- Prevention
- Lessons learned
- Interview questions
- References

---

## Difficulty Levels

| Level | Difficulty | Example |
|---|---|---|
| 🟢 L1 | Basic | Incorrect subnet mask |
| 🔵 L2 | Intermediate | OSPF area mismatch |
| 🟡 L3 | Advanced | BGP next-hop resolution failure |
| 🟠 L4 | Expert | EVPN route import failure |
| 🔴 L5 | Production-style | Intermittent multicast packet loss under load |

## Case Status

| Status | Meaning |
|---|---|
| 📋 Planned | Scenario identified |
| 🚧 In Progress | Investigation or lab development underway |
| 📝 Documented | Analysis and solution documented |
| 🧪 Reproduced | Failure successfully reproduced in a lab |
| ✅ Verified | Failure reproduced, resolved and recovery verified |
| 🤖 Automated | Repeatable deployment and validation implemented |

---

## Learning Roadmap

### Phase 1 — Network Fundamentals

- [ ] ARP resolution failure
- [ ] Duplicate IP address
- [ ] DHCP address assignment failure
- [ ] DNS resolution failure
- [ ] Incorrect subnet mask
- [ ] Default gateway misconfiguration
- [ ] Path MTU discovery failure
- [ ] TCP three-way handshake failure
- [ ] TCP retransmissions
- [ ] TCP zero window

### Phase 2 — Switching and Routing

- [ ] VLAN mismatch
- [ ] Trunk allowed VLAN mismatch
- [ ] Native VLAN mismatch
- [ ] Unexpected STP root bridge
- [ ] Layer 2 forwarding loop
- [ ] LACP negotiation failure
- [ ] OSPF neighbor stuck in EXSTART
- [ ] OSPF route missing from routing table
- [ ] BGP neighbor stuck in Active
- [ ] BGP next-hop unreachable
- [ ] Incorrect BGP best-path selection
- [ ] Route redistribution failure

### Phase 3 — Enterprise and WAN

- [ ] MPLS label distribution failure
- [ ] MPLS L3VPN connectivity failure
- [ ] VRF route leaking issue
- [ ] DMVPN spoke-to-spoke failure
- [ ] IPsec tunnel established but no traffic
- [ ] Multicast RPF failure
- [ ] IGMP snooping issue
- [ ] Asymmetric routing through a firewall

### Phase 4 — Linux and Network Performance

- [ ] Linux routing table misconfiguration
- [ ] Socket receive buffer overflow
- [ ] NIC receive queue drops
- [ ] TCP throughput degradation
- [ ] Packet reordering
- [ ] Microburst-induced packet loss
- [ ] QoS queue congestion
- [ ] CPU and IRQ affinity issues

### Phase 5 — Data Center Networking

- [ ] BGP underlay connectivity failure
- [ ] VXLAN VTEP reachability failure
- [ ] EVPN Type 2 route missing
- [ ] EVPN Type 5 route import failure
- [ ] Anycast gateway inconsistency
- [ ] ECMP traffic imbalance
- [ ] Overlay MTU mismatch
- [ ] MLAG consistency failure

### Phase 6 — Low-Latency and Financial Networks

- [ ] Multicast market data sequence gaps
- [ ] Intermittent UDP packet loss
- [ ] PTP synchronization failure
- [ ] Hardware timestamp inconsistency
- [ ] Excessive tail latency
- [ ] NUMA-related performance degradation
- [ ] Kernel bypass receive queue drops

### Phase 7 — AI and HPC Networking

- [ ] RDMA connectivity failure
- [ ] RoCEv2 performance degradation
- [ ] PFC configuration mismatch
- [ ] PFC pause storm
- [ ] ECN marking misconfiguration
- [ ] InfiniBand link degradation
- [ ] NCCL collective communication timeout
- [ ] GPU-to-NIC affinity mismatch
- [ ] Distributed training throughput degradation

---

## Lab Environment

### Network Operating Systems

- Cisco IOS / IOS XE
- Cisco NX-OS
- Arista EOS
- Juniper Junos
- FRRouting
- Linux

### Lab Platforms

- Containerlab
- Docker
- Linux Network Namespaces
- EVE-NG
- GNS3
- Cisco Modeling Labs

### Troubleshooting Tools

| Tool | Purpose |
|---|---|
| Wireshark | Packet-level protocol analysis |
| tcpdump | Command-line packet capture |
| tshark | Automated packet analysis |
| ping | Basic reachability testing |
| traceroute | Forwarding path investigation |
| mtr | Continuous path diagnostics |
| iperf3 | Throughput and packet loss testing |
| dig | DNS investigation |
| ss | Socket and TCP state inspection |
| iproute2 | Linux network configuration and diagnostics |
| ethtool | NIC statistics and hardware settings |
| tc | Traffic control and network impairment simulation |
| perf | Linux performance profiling |
| eBPF | Kernel-level observability |
| rdma-core | RDMA management and diagnostics |
| NCCL Tests | GPU collective communication benchmarking |

### Automation and Monitoring

- Python
- Ansible
- Netmiko
- NAPALM
- Nornir
- pytest
- Prometheus
- Grafana

---

## Example Troubleshooting Scenario

### BGP-007 — Next Hop Unreachable

**Difficulty:** 🟡 Advanced

**Scenario:** A BGP session is established and a prefix is received,
but the destination remains unreachable.

### Topology

```mermaid
flowchart LR
    R1["R1<br/>AS 65001"] ---|eBGP| R2["R2<br/>AS 65002"]
    R2 ---|iBGP| R3["R3<br/>AS 65002"]
    NET["192.0.2.0/24"] --- R1
```

### Symptoms

- BGP sessions are established.
- R3 receives the prefix 192.0.2.0/24.
- The BGP next hop is unreachable from R3.
- The route is absent from the IP routing table.

### Investigation

```bash
show ip bgp summary
show ip bgp 192.0.2.0/24
show ip route
show ip route <next-hop>
ping <next-hop>
```

### Root Cause

By default, an iBGP speaker generally preserves the next-hop
attribute when advertising an eBGP-learned route to an iBGP peer.

R3 has no route to the original external next hop and therefore
cannot resolve the BGP next hop.

### Resolution

Configure next-hop-self on R2 toward R3, assuming R3 can reach
R2's peering address.

```cisco
router bgp 65002
 address-family ipv4
  neighbor <R3-IP> next-hop-self
```

### Verification

- Confirm that the BGP next hop is reachable.
- Confirm that the prefix becomes valid and selected.
- Verify installation in the routing table.
- Verify forwarding table entries.
- Test end-to-end connectivity and the return path.

### Interview Follow-Up Questions

1. Why does iBGP preserve the original next hop?
2. Can a BGP session be established while routes remain unusable?
3. What is recursive next-hop resolution?
4. What is the difference between the BGP table, RIB and FIB?
5. What alternatives exist to next-hop-self?

---

## Additional Resources

| Directory | Description |
|---|---|
| [Tools](./tools/) | Troubleshooting tool guides |
| [Labs](./labs/) | Reusable network lab environments |
| [Cheat Sheets](./cheatsheets/) | Vendor-specific command references |
| [Interview](./interview/) | Scenario-based interview preparation |
| [Templates](./templates/) | Investigation and RCA templates |
| [Scripts](./scripts/) | Deployment and verification scripts |

---

## How to Use This Repository

### Self-Study

1. Select a networking topic.
2. Review the protocol fundamentals.
3. Read the challenge without opening the solution.
4. Develop your own troubleshooting hypotheses.
5. Investigate the available evidence.
6. Compare your findings with the documented solution.

### Hands-On Practice

1. Deploy the provided lab topology.
2. Reproduce the failure.
3. Collect diagnostic information.
4. Identify the root cause.
5. Implement the fix.
6. Verify recovery.
7. Document your findings.

### Interview Preparation

Practice explaining each scenario using the following structure.

- What was the problem?
- How did you narrow down the scope?
- What evidence did you collect?
- Which hypotheses did you eliminate?
- What was the root cause?
- How did you resolve the issue?
- How did you verify the solution?
- How would you prevent recurrence?

---

## Progress

| Milestone | Target |
|---|---:|
| Foundation | 20 cases |
| Intermediate | 50 cases |
| Advanced | 100 cases |
| Specialized Networking | 200 cases |
| Comprehensive Knowledge Base | 300 cases |

Progress will be updated as cases are documented and verified.

---

## References

- [IETF RFC Editor](https://www.rfc-editor.org/)
- [Cisco Documentation](https://www.cisco.com/)
- [Arista Documentation](https://www.arista.com/)
- [Juniper Documentation](https://www.juniper.net/documentation/)
- [FRRouting Documentation](https://docs.frrouting.org/)
- [Containerlab Documentation](https://containerlab.dev/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [NVIDIA Networking Documentation](https://docs.nvidia.com/networking/)

---

## Disclaimer

This repository is intended for educational purposes and authorized
network troubleshooting practice.

Lab scenarios should be performed in isolated environments.
Configuration examples must be reviewed before production use.

Simulated scenarios, theoretical investigations and hardware-verified
experiments are labeled according to their validation status.

---

## Author

**Haiyu Li**

CCNP Enterprise

Areas of interest:

- Enterprise Routing and Switching
- Data Center Networking
- Network Automation
- Network Performance Engineering
- Low-Latency Financial Networks
- AI/HPC Networking

---

> A network engineer should be able to explain not only why a network
> works, but also why it fails.
````