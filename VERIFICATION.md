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
| Suspend and hibernation | Disabled for server use; not requalified |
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

## Scope

IOMMU disablement reduces hardware DMA protection and can prevent secure direct assignment of devices to virtual machines. It should be treated as a targeted workaround, not a default configuration for other systems.

The original ACPI graphics errors were not proved to cause the fault. No claim is made that the IOMMU change repairs battery telemetry, historical S3 resume, unrelated ACPI errors or other models. No long-duration reliability or abrupt-power-loss testing was completed here.

Machine identifiers, network addresses and raw screenshots have intentionally been omitted from the public record.
