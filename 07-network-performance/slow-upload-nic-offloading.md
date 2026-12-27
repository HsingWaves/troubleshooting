# Extremely Slow Upload Speed — NIC Offloading and Endpoint Issues

## Problem description

OneDrive uploads were extremely slow on a wired Windows PC. A speed test showed severe **asymmetric throughput**. The download rate approached 1 Gbps while upload stayed below 1 Mbps.

| Reported speed test | Download | Upload |
|---|---:|---:|
| Affected PC, initial test | 947.91 Mbps | 0.43 Mbps |
| Known-good laptop, same cable and switch port | Unreported | 930.74 Mbps |
| Affected PC after both changes | Unreported | 835.62 Mbps |

These figures measure speed-test throughput. OneDrive sync speed was not measured after removal.

## Network topology

```mermaid
flowchart LR
    A["Affected PC"] -->|Test A| C["Same Ethernet cable"]
    B["Known-good laptop"] -->|Test B| C
    C --> S["Same switch port"] --> I["Internet"]
    I --> T["Speed test server"]
    I --> O["OneDrive"]
```

## Troubleshooting steps

1. **Compare directions.** Fast downloads showed that the connection could carry substantial inbound traffic. Upload needed a separate test.
2. **Swap endpoints.** The laptop reached 930.74 Mbps upstream using the same cable and port. This A/B test narrowed the investigation to the PC, its configuration or how its NIC interacted with the switch.
3. **Suggested follow-up — compare adapters.** Disconnect Ethernet and repeat the test over Wi-Fi on the affected PC. Use the same test server. A large improvement would point toward the wired path, although Wi-Fi also changes the access network.
4. **Suggested follow-up — check competing traffic.** Watch per-process send rates in Resource Monitor before starting the test. Pause sync or backup jobs individually and retest.
5. **Suggested follow-up — inspect the NIC.** Record the driver version, link speed, error counters and offload settings. Test one change at a time, restoring the baseline between trials.

## Diagnostic commands

These Windows PowerShell examples assume an adapter named `Ethernet`. Compare statistics before and after an upload.

```powershell
Get-NetAdapter -Name Ethernet | Format-List Name, Status, LinkSpeed, DriverInformation
Get-NetAdapterStatistics -Name Ethernet
Get-NetAdapterAdvancedProperty -Name Ethernet
resmon.exe
```

In Resource Monitor, open **Network** and sort processes by **Send (B/sec)**. Check for sustained traffic while the speed test is idle.

## Root cause analysis

NIC offloading moves work such as TCP segmentation or checksum calculation from the CPU to the adapter. A driver or hardware issue could impair transmission. A background application consuming upstream capacity could produce similar symptoms.

**Neither hypothesis was confirmed.** The laptop test isolated the problem to the original endpoint environment. The recovery test changed two variables together, so it could not distinguish their effects.

## Resolution

NIC offload settings were disabled and OneDrive was uninstalled. Upload throughput recovered to **835.62 Mbps**. The specific offload features changed were not recorded. To isolate the cause during a recurrence, first pause OneDrive with offloads unchanged, then test individual offload settings with application activity held constant.

## Key takeaways

- Keep the cable and switch port fixed when comparing endpoints.
- Record separate upload and download baselines. Repeat each test after a single change.
- Check CPU usage before retaining an offload workaround. The host may have to do more work.

## Interview questions and answers

1. **What did the laptop test establish?** The shared cable and port supported high upload throughput with another endpoint.
2. **Why try Wi-Fi?** It bypasses the wired NIC while preserving the PC and its applications.
3. **Did uninstalling OneDrive fix the issue?** Its individual effect is unknown because offload settings changed at the same time.

## Reference

[Intel Community discussion of slow Killer Ethernet uploads](https://community.intel.com/t5/Ethernet-Products/killer-ethernet-2500-version-2-slow-upload-speeds/m-p/1460178#M32379)
