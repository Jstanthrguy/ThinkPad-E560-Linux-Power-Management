# Acknowledgments

This case report extends prior community knowledge to a tested ThinkPad E560. It does not claim discovery of the Intel IOMMU workaround.

## Rangee

[Lenovo ThinkPad L560 - Does not power off after shutdown](https://kb.rangee.com/Hardware/Lenovo/Lenovo%20L560%20-%20Schaltet%20nach%20dem%20Herunterfahren%20nicht%20ab/) — Rangee Knowledge Base, last modified by Tobias Wintrich on November 18, 2025.

This article described incomplete shutdown on an L560 and recommended disabling Intel IOMMU. It supplied the decisive lead for the E560 investigation. Thank you to Tobias Wintrich and the Rangee team for making the information accessible.

## Ask Ubuntu

[fvclaus's answer, October 10, 2024](https://askubuntu.com/questions/1512393/ubuntu-24-04-lts-does-not-wake-up-or-repond-after-being-idle-for-some-time/1542076) describes a successful use of the same parameter on a ThinkPad L560 following an Ubuntu upgrade. Other responses show that the workaround is not universal.

## Technical reference

[Linux kernel command-line parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) documents the Intel IOMMU driver option.

## Purpose

This E560 was being prepared as a dedicated household reading-library server. Sharing the results is a way to return the favor to the people whose documentation made it possible to finish the repair.

Physical testing and observations: James Owen. Diagnostic collaboration and drafting assistance: ChatGPT. This is an independent community report, not an endorsement by the referenced contributors.
