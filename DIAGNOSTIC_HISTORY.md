# Diagnostic history

## Background

The E560 was being repurposed as a household digital library server. A previous Debian Bookworm installation had exhibited progressive instability, and Windows 10 had exhibited S3 resume trouble: the operator recalled rapid fan acceleration followed by abrupt power loss during wake. These historical symptoms motivated investigation but were not demonstrated to share a root cause with the current Linux shutdown problem.

On Xubuntu, shutdown via SSH or local commands repeatedly left the red indicators illuminated or required a sustained power-button press before a subsequent startup. Some apparently successful shutdowns proved incomplete when normal restart was attempted.

## Eliminating competing explanations

| Intervention or observation | Outcome |
|---|---|
| Battery charged to 100%, AC attached | Failure persisted |
| Battery removed, AC-only operation following power reset | Failure persisted |
| Local shutdown and lid-open shutdown | Failure reproduced |
| Temporary AMD driver blacklist (amdgpu,radeon) | Failure persisted; graphics-related ACPI errors disappeared |
| BIOS Wake-on-LAN disabled | Failure persisted |
| UEFI only / CSM disabled | Failure persisted |
| Shutdown from login screen without an XFCE user session | Failure persisted |
| Older installed kernel 7.0.0-14-generic | Failure persisted |
| Lenovo UEFI motherboard diagnostics | IRQ, PCI/PCIe, RTC and quick USB passed; DMA not applicable |
| Exit Lenovo diagnostics | Returned to Lenovo POST normally |
| GRUB command `halt` | Physical power-off twice, with normal startup after first test |
| Linux systemd emergency target | Failure persisted |
| Dracut pre-mount breakpoint | Failure persisted before installed root filesystem was mounted |
| Temporary ACPI disabled | Failure persisted; not a decisive comparison because ACPI power-off capability may be removed |
| Dracut pre-mount with `intel_iommu=off` | Physical power-off succeeded |
| Full Xubuntu with `intel_iommu=off` | Physical power-off succeeded |

Tests were performed on one machine in an evolving diagnostic session, not a laboratory factorial experiment. Not all settings were independently varied. The AMD blacklist and ACPI override were not retained.

## Evidence at the failure boundary

A prior shutdown journal contained these selected lines (timestamps and machine identifiers omitted):

```text
Reached target shutdown.target - System Shutdown.
Reached target final.target - Late Shutdown Services.
Reached target poweroff.target - System Power Off.
Shutting down.
Syncing filesystems and block devices.
Sending SIGTERM to remaining processes...
Journal stopped
```

This journal by itself could not prove physical power-off or the exact failing step.

A subsequent Dracut pre-mount test, using `rd.break=pre-mount rd.shell loglevel=7`, verified that no disk-backed root filesystem was mounted and no swap was active. The machine stalled after a forced direct power-off request. In a later pre-mount test using ordinary `systemctl poweroff`, the console reached:

```text
Reached target poweroff.target - System Power Off.
reboot: Power down
```

The machine remained powered. The last line indicates entry into the kernel's final power-off path; it does not identify the precise failing callback or hardware operation. Two preceding bus-connection warnings did not prevent the shutdown targets from completing.

The decisive observation was that GRUB could power off the same machine, while Linux could not. That shifted investigation away from assuming an inherently defective motherboard.

## Breakthrough

The Rangee L560 knowledge base article suggested disabling Intel IOMMU. The test was repeated from GRUB with:

```text
rd.break=pre-mount rd.shell loglevel=7 intel_iommu=off
```

The active kernel command line was checked, with ACPI left enabled. Normal `systemctl poweroff` from the pre-mount shell succeeded. The same parameter alone was then used for a normal Xubuntu boot and shutdown, also successfully.

The change was subsequently made persistent through GRUB, with successful restart and SSH reconnection. Both GPU drivers remained bound. See [verification](VERIFICATION.md) for the final results.

## Supplementary S3 investigation

Suspension was initially disabled as a protective measure because of the historical resume failure and intended server role. After the shutdown workaround was verified, manual S3 suspension was restored for a separate test series while retaining `intel_iommu=off`. The production media SSD was still disconnected.

Three controlled suspend/resume cycles succeeded, with elapsed intervals of 39 seconds, 1 minute 33 seconds and 5 minutes 25 seconds. Kernel logs confirmed ACPI S3 entry and exit, and the final kernel counters reported three successes and zero failures. The operator observed the normal slowly fading red indicators during suspension. Ethernet and Wi-Fi interface state and addressing recovered, and wired SSH access was independently confirmed after every cycle.

See [S3 verification evidence](VERIFICATION.md#acpi-s3-suspend-and-resume). The result broadens the demonstrated working Linux power-management behavior; it does not identify the historical Windows failure mechanism or establish that disabling IOMMU was necessary for successful Linux S3 resume. An otherwise identical IOMMU-enabled S3 comparison was not performed.

## Interpretation

The evidence supports an IOMMU-dependent failure on this E560 configuration and a practical workaround. It does not establish whether the underlying cause is Linux code, firmware tables, chipset behavior, a device interaction, or a combination. The original Windows and Debian problems have not been retested.

The investigation deliberately avoided further forced power-off tests once the workaround was established. The production media SSD was disconnected throughout the diagnostic work. Do not reproduce forced shutdown experiments on a mounted production filesystem.
