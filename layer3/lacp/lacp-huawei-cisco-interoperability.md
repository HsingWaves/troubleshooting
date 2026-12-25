# LACP Interoperability Issue Between Huawei CE12800 and Cisco ASR 9010

## Network topology

Two physical links connected the Huawei Eth-Trunk to a Cisco IOS XR Bundle-Ether. The labels show the Huawei port on the left and its Cisco peer on the right.

```mermaid
flowchart LR
    H["Huawei CE12800<br/>Eth-Trunk 1"] ---|"1/0/47 ↔ 0/2/0/0"| C["Cisco ASR 9010<br/>IOS XR · Bundle-Ether1"]
    H ---|"1/0/48 ↔ 0/2/0/1"| C
```

## Problem description

Both devices used LACP, but neither aggregated interface came up. Pings between the directly connected IP addresses failed. Cisco `show bundle` reported the following message.

```text
Partner is not Synchronized
(Waiting, Standby, or LAG ID mismatch)
```

The message points to member selection and synchronization. It lists several possible conditions, so a LAG ID mismatch alone cannot be inferred. Check each physical member before investigating IP routing.

## Test results

The table records the observed aggregate states and ping results. Huawei **static** and **dynamic** refer to `lacp-static` and `lacp-dynamic`, respectively.

| Huawei | Cisco | Huawei State | Cisco State | Ping |
|---|---|---|---|---|
| static | active | DOWN | DOWN | Failed |
| static | passive | DOWN | DOWN | Failed |
| static | on | DOWN | DOWN | Failed |
| dynamic | active | UP | UP | Success |
| dynamic | passive | UP | UP | Success |
| dynamic | on | DOWN | UP | Failed |
| manual | active | DOWN | DOWN | Failed |

The most useful comparison is the first and fourth rows. Cisco remained active while Huawei changed modes. Both aggregates came up and ping succeeded. The sixth row also shows why checking only the Cisco interface can be misleading.

## Configuration examples

These **illustrative configurations** assume 10 Gigabit Ethernet ports and use documentation addresses. Confirm interface names and mode-change prerequisites on the installed software. The snippets show the intended settings and omit unrelated configuration.

### Failed in this case — Huawei lacp-static with Cisco active

**Huawei CE12800**

```text
system-view
interface Eth-Trunk 1
 undo portswitch
 mode lacp-static
 ip address 192.0.2.1 255.255.255.252
 quit
interface 10GE 1/0/47
 eth-trunk 1
 quit
interface 10GE 1/0/48
 eth-trunk 1
 quit
commit
```

**Cisco ASR 9010 running IOS XR**

```text
configure
interface Bundle-Ether1
 ipv4 address 192.0.2.2 255.255.255.252
 no shutdown
 exit
interface TenGigE0/2/0/0
 bundle id 1 mode active
 no shutdown
 exit
interface TenGigE0/2/0/1
 bundle id 1 mode active
 no shutdown
 exit
commit
```

### Working in this case — Huawei lacp-dynamic with Cisco active

Keep the Cisco configuration above. On Huawei, replace the Eth-Trunk mode line with the following setting, retaining both members and the IP address.

```text
interface Eth-Trunk 1
 mode lacp-dynamic
```

## Troubleshooting commands

Start by checking physical carrier, speed and port mapping on both links. Then compare the two devices' views of each member.

| Platform | Command | What to check |
|---|---|---|
| Huawei | `display eth-trunk 1` | Operating mode, selected members and minimum active links |
| Huawei | `display lacp statistics eth-trunk 1` | Repeat to see whether transmit and receive counters advance on each port |
| IOS XR | `show bundle` | Active members and reasons for exclusion |
| IOS XR | `show lacp bundle Bundle-Ether 1` | Local and peer IDs, keys and state flags |
| IOS XR | `show interfaces Bundle-Ether1` | Interface state, line protocol, traffic and errors |

For `show lacp`, use the full bundle-specific form above. The ASR 9000 command reference documents subcommands under this prefix. Use `show lacp counters Bundle-Ether 1` to compare Cisco counters with Huawei's.

## Technical analysis

**Negotiation.** Cisco active initiates LACP exchanges. Passive responds when a peer initiates, so two passive peers cannot start negotiation. Cisco `on` forces local bundling without LACP. Huawei manual mode also aggregates without LACP. Huawei `lacp-static` uses manually assigned members and LACP to select forwarding links. Dynamic LACP also negotiates membership but can allow independent member forwarding under certain conditions, such as a server booting without LACP. Check platform behavior before relying on fallback.

**Actor and Partner.** Each port sends LACP data units (LACPDUs) describing itself as the Actor and its current view of the peer as the Partner. Compare one end's Actor information with the opposite end's Partner information. Increasing counters confirm exchange, but the peers may still disagree about membership.

**System ID and Operational Key.** The System ID combines system priority and a MAC address. The Operational Key identifies ports eligible to aggregate on that system. Both local members should share a local key and learn the same remote System ID and remote key. The two devices can use different numeric keys.

**Forwarding state.** Synchronization indicates that a port agrees with its peer about aggregation membership. Collecting permits incoming data frames. Distributing permits outgoing data frames. With Cisco forced to `on`, local link conditions can bring the bundle up without peer agreement. Huawei remained down in that test, leaving no usable end-to-end path.

## Important technical caveat

[Huawei's CE interoperability table](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ce/en/content/ce/02_edesk_dc_trunk_down/edesk_dc_trunk_down_edesk004.html) explicitly supports **lacp-static with Cisco active or passive**. The reported failure does not establish a general incompatibility.

**Root cause remains unconfirmed.** Possible causes include one-way LACPDU loss, incorrect member assignment or inconsistent operational keys. Compare per-port counters and partner information during a recurrence. The available evidence cannot establish a software defect or explain why changing modes worked.

## Resolution and verification

**Confirmed workaround.** Changing Huawei to `lacp-dynamic` while keeping Cisco active restored both aggregates and IP reachability in this case. The following checks are recommended to verify full recovery. Only aggregate state and ping results were reported.

1. Confirm both Huawei members are selected and both Cisco members are active. Match each port to its expected peer.
2. Verify synchronization, collecting and distributing on both links at both ends. Check that LACPDU counters continue increasing in both directions.
3. Ping each peer from the opposite aggregate address. With the example addresses, test from 192.0.2.1 to 192.0.2.2 and back.
4. During a maintenance window, confirm the minimum-link policy permits one active member. Run continuous pings, disable one link and check traffic on the survivor. Restore the link, wait for synchronization and repeat on the other member. Record packet loss and confirm both links rejoin.

## 

1. **Why can active/passive work?** The active peer initiates LACP and the passive peer responds.
2. **Does Huawei static mean Cisco on?** No. Huawei static LACP exchanges LACPDUs. Cisco on bypasses negotiation.
3. **Must the operational keys match across devices?** No. Check key consistency among members on each system.
4. **Does a successful ping prove redundancy?** No. One flow can use a single member. Test each link independently.
5. **What did the mode change prove?** It demonstrated a working configuration. The original synchronization failure still needs evidence to establish its cause.

## Command references

- [Huawei CE protocol exchange checks](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ce/en/content/ce/02_edesk_dc_trunk_down/edesk_dc_trunk_down_edesk005.html)
- [Cisco ASR 9000 link bundling commands](https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/interfaces/command/reference/b-interfaces-hardware-component-cr-asr9000/b-interfaces-hardware-component-cr-ask9000_chapter_01000.html)
- [Cisco ASR 9000 interface configuration guide](https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/interfaces/configuration/guide/b-interfaces-hardware-component-cg-asr9000-711x.pdf#page=96)
