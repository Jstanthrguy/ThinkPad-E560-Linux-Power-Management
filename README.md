# ThinkPad E560: Linux power-management workaround

**Verified on one Lenovo ThinkPad E560, December 4, 2026.**

If your E560 shuts down Linux but the red ThinkPad indicators stay on, and you must hold the power button before it can start again, this kernel parameter may help:

```text
intel_iommu=off
```

On the tested E560 this restored normal shutdown, restart, and closed-lid Wake-on-LAN cold startup. Both Intel and AMD graphics drivers remained bound. A subsequent test series also verified three successful ACPI S3 suspend/resume cycles with both network interfaces recovering. The workaround was independently tested first in a pre-mount initramfs environment, then in normal Xubuntu operation.

> **Security and compatibility trade-off:** This disables the Intel IOMMU driver, reducing DMA isolation and affecting device passthrough. It is not a universal Linux performance or stability recommendation. Do not use it where IOMMU-backed isolation is required. The underlying defect has not been identified. S3 suspend/resume passed three short-duration tests; hibernation and long-term reliability remain untested.

## Tested configuration

| Component | Value |
|---|---|
| Machine | ThinkPad E560, type 20EV |
| CPU | Intel Core i7-6500U |
| RAM | 16 GB |
| Firmware | R00ET69W (1.44), June 13, 2022 |
| Embedded controller | R00HT69W (1.44) |
| Intel ME | 11.8.92.4222 |
| Operating system | Xubuntu 26.04.1 LTS |
| Working kernel | 7.0.0-44-generic |
| Earlier kernel exhibiting failure | 7.0.0-14-generic |
| Graphics | Intel HD 520 (i915), AMD Mars / Radeon R7 M370 (amdgpu) |
| Boot mode during successful tests | UEFI only, CSM disabled; Secure Boot off |

## Try it for one boot first

Save your work and keep a recovery path available. At the GRUB menu, select the normal Ubuntu entry, press **e**, and append `intel_iommu=off` to the line beginning with `linux`. Preserve other required parameters. Press Ctrl+X or F10 to boot. This edit is temporary.

After booting, check:

```bash
cat /proc/cmdline
sudo systemctl poweroff
```

Observe whether the power indicators extinguish. Verify a normal momentary power-button startup. Repeat with a temporary edit before testing restart. Do not mistake loss of SSH connectivity for successful hardware power-off.

## Make it persistent only if the test works

For Ubuntu-family systems using GRUB, back up and edit the configuration:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.before-iommu
sudo nano /etc/default/grub
```

Append the parameter inside the existing `GRUB_CMDLINE_LINUX_DEFAULT` value, preserving any other needed parameters. Example:

```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_iommu=off"
```

```bash
sudo update-grub
sudo reboot
```

After reboot, verify `cat /proc/cmdline` and repeat the shutdown/startup and restart tests. To revert, remove just `intel_iommu=off` from the configuration, run `sudo update-grub`, and reboot. A temporary GRUB edit can also remove the parameter for one boot. Other bootloaders and distributions require their own configuration procedure.

## Additional finding: S3 suspend/resume

With `intel_iommu=off` retained, manual suspension was re-enabled and three ACPI S3 (`deep`) cycles completed successfully, with no recorded suspend failures. The longest suspend-to-resume interval was 5 minutes 25 seconds. The red ThinkPad indicators slowly faded in and out during suspension, and Ethernet, Wi-Fi and SSH connectivity recovered after resume. See the [S3 test evidence](VERIFICATION.md#acpi-s3-suspend-and-resume) for the test conditions and limitations.

The machine had historically exhibited a fan surge followed by abrupt power loss when resuming from S3 under Windows 10. The successful Linux tests are consistent with a possible shared platform-level incompatibility, but do not establish the cause of the historical Windows failure. No Windows retest or controlled Linux S3 comparison with IOMMU enabled was performed.

## Further reading

- [Diagnostic history](DIAGNOSTIC_HISTORY.md): what failed, what succeeded, and how the boundary was isolated.
- [Verification and limitations](VERIFICATION.md): evidence, Wake-on-LAN configuration, and untested behavior.
- [Acknowledgments](ACKNOWLEDGMENTS.md): the prior L560 report that provided the breakthrough.

This is a community case report, not a Lenovo or upstream Linux fix. Results on other systems may differ. Reports of successful or unsuccessful reproduction are welcome, with hardware model, firmware, kernel version and sanitized observations.

## Contributions and license

This project documents independent validation of a previously published workaround on the ThinkPad E560. It does not claim original discovery of the workaround. See [Acknowledgments](ACKNOWLEDGMENTS.md) for prior work.

Community contributions are welcome through issues and pull requests, including unsuccessful reproductions, corrections, and results from other hardware or kernel versions. Please distinguish observed results from hypotheses and omit private identifiers. Submit only material you have the right to share under the documentation license.

The original documentation in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full terms. Attribution may identify this repository and its contributors. This license does not extend to third-party works, trademarks, or external resources cited here.
