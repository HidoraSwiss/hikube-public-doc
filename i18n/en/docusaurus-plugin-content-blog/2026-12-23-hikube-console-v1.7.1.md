---
title: Hikube Console v1.7.1
authors: [hikube]
tags: [release]
---

The console shows the Windows licence of each VM and warns you when changing the system disk affects its billing.

<!-- truncate -->

## Added

- **VM instances** — The page of a Windows VM shows its licence: **Hikube licence**, **Your own licence** or **Not billed**. See [Windows license](/services/compute/concepts/#windows-license).

- **VM instances** — Before you replace the system disk of a VM, the summary tells you whether the Windows licence starts or stops being billed at the next start.

## Changed

- **VM instances** — For a VM created on an existing disk, the estimated cost takes the Windows licence of that disk into account. When the console cannot confirm this licence, it leaves it out of the amount and says so.

- **VM instances** — The wizard no longer offers a cloud-init script for a VM created on an existing Windows disk.

- **VM instances** — When an instance type is too small for a VM, the error message gives the minimum vCPU and memory.

## Fixed

- **Error messages** — Error banners are readable again in the light theme.

- **SSH keys** — The message shown for an invalid SSH key gives the expected format.

- **Disks** — The URL of a custom image is no longer reported as an error before you enter it.
