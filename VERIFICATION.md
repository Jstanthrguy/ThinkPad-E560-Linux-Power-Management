# Verification and limitations

Test date: December 4, 2026. Results concern the single E560 described in the [README](README.md).

| Item | Result |
|---|---|
| Pre-mount power-off with Intel IOMMU disabled | Observed successful |
| Full Xubuntu power-off with Intel IOMMU disabled | Observed successful |
| Persistent GRUB parameter | Verified after restart |
| Normal restart and wired SSH reconnection | Verified |
| Closed-lid remote shutdown | Operator confirmed indicators extinguished |
| Wake-on-LAN cold start from powered-off state | Operator confirmed indicators and fan; SSH recovered |
| Subsequent operator-issued Wake-on-LAN and SSH | Successful |
| Both graphics drivers bound | Verified by lspci |
| Hardware-accelerated rendering | Not tested |
| Battery charge thresholds retained after cold start | 75% / 80%, verified |
| Local graphical login after opening lid | Operator confirmed |
| ACPI S3 suspend/resume | Three successful cycles, zero recorded failures |
| Ethernet and Wi-Fi interface/address recovery; wired SSH after S3 resume | Verified after all three cycles |
| S4 hibernation and hybrid sleep | Not tested; remain disabled |
| Long-term reliability | Not established |

## Sanitized verification excerpts

After the persistent GRUB change and reboot, `/proc/cmdline` included:

```text
ro quiet splash intel_iommu=off
```

The graphics PCI IDs and driver bindings were:

```text
8086:1916  Intel HD Graphics 520
           Kernel driver in use: i915
1002:6600  AMD Mars / Radeon family
           Kernel driver in use: amdgpu
```

These establish binding, not benchmarked acceleration or all graphics features.

## Wake-on-LAN

The E560 was connected to AC power and wired Ethernet, with BIOS Wake-on-LAN restored (AC Only selected for the intended deployment). NetworkManager was configured for persistent magic-packet wake. For another machine, substitute its actual connection name and interface after identifying them with `nmcli device status`:

```bash
sudo nmcli connection modify "<connection-name>" 802-3-ethernet.wake-on-lan magic
sudo ethtool -s <ethernet-interface> wol g
sudo ethtool <ethernet-interface> | grep -i wake-on
nmcli -g 802-3-ethernet.wake-on-lan connection show "<connection-name>"
```

Replace placeholders before running. Expected active mode: `Wake-on: g`; persistent profile: `magic`.

From another machine on the same trusted LAN, install the distribution's wakeonlan utility and use its broadcast address and the E560's **wired** MAC address:

```text
wakeonlan -i <LAN-broadcast-address> <E560-Ethernet-MAC>
```

Keep AC and Ethernet connected. Shut down normally, verify physical power-off, then send the packet. After startup, verify SSH or the required local service. No router port forwarding is necessary for the demonstrated local-network setup.

The successful cold start retained the IOMMU parameter and the battery thresholds. The lid sensor still reported closed.

## ACPI S3 suspend and resume

Supplementary tests on December 4, 2026, used kernel 7.0.0-44-generic with the persistent `intel_iommu=off` parameter. The production media SSD remained disconnected. AC power was retained for the controlled tests; manual suspension was re-enabled by unmasking `sleep.target` and `suspend.target`, without enabling hibernation or hybrid sleep.

The selected sleep mode was verified using `cat /sys/power/mem_sleep`:

```text
s2idle [deep]
```

The operator initiated manual suspension and physically woke the machine. Kernel journal timestamps establish the following elapsed suspend-entry-to-exit intervals (including transition overhead, not exact S3 residency):

| Cycle | Suspend entry | Suspend exit | Elapsed | Result |
|---|---|---|---|---|
| 1 | 21:52:37 | 21:53:16 | 39 seconds | PASS |
| 2 | 21:54:46 | 21:56:19 | 1 minute 33 seconds | PASS |
| 3 | 21:57:16 | 22:02:41 | 5 minutes 25 seconds | PASS |

Times are local (PST, UTC-08:00). Each cycle was independently inspected through SSH after resume. Selected kernel journal lines from the first cycle, with machine identifiers and timestamps omitted:

```text
PM: suspend entry (deep)
ACPI: PM: Preparing to enter system sleep state S3
ACPI: PM: Saving platform NVS memory
ACPI: PM: Low-level resume complete
ACPI: PM: Restoring platform NVS memory
ACPI: PM: Waking up from system sleep state S3
Restarting tasks: Done
PM: suspend exit
```

The second and third cycles likewise recorded deep suspend entry, successful low-level resume, wake from S3 and suspend exit. Systemd recorded successful completion of the first suspend operation. The operator observed slowly fading red ThinkPad indicators during the second suspension, consistent with normal sleep indication.

Final kernel statistics, read from `/sys/power/suspend_stats/`:

```text
success:           3
fail:              0
last_failed_errno: 0
```

Both Ethernet and Wi-Fi had active IPv4 addresses and default routes after each resume, with Ethernet retaining routing priority (metric 100 versus Wi-Fi 600). Wired SSH access from another LAN computer succeeded after each cycle. The operator reported immediate network recovery on the first cycle; exact recovery latency was not measured. Wi-Fi connectivity was not separately exercised by an independent end-to-end traffic test during these cycles.

These results establish repeatable short-duration ACPI S3 operation with the workaround active on this configuration. They do not establish that IOMMU disablement was necessary for S3 recovery: an otherwise identical IOMMU-enabled suspend control was not run. The historical Windows 10 S3 failure (fan surge followed by abrupt power loss) was not retested. Overnight suspension, battery-only suspension, Wake-on-LAN from S3 and hibernation were not qualified. For continuous server availability, automatic suspension should remain disabled; manual S3 operation is available when needed.

## Scope

IOMMU disablement reduces hardware DMA protection and can prevent secure direct assignment of devices to virtual machines. It should be treated as a targeted workaround, not a default configuration for other systems.

The original ACPI graphics errors were not proved to cause the fault. No claim is made that the IOMMU change repairs battery telemetry, the historical Windows S3 failure, unrelated ACPI errors or other models. Successful Linux S3 operation was demonstrated with the workaround active, but its causal role in S3 recovery was not isolated. No long-duration reliability or abrupt-power-loss testing was completed here.

Machine identifiers, network addresses and raw screenshots have intentionally been omitted from the public record.
