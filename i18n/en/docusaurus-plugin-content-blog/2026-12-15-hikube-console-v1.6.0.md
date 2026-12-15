---
title: Hikube Console v1.6.0
authors: [hikube]
tags: [release]
---

This release copies a disk from the console, shows the month's usage as the platform computes it, and displays the public addresses of Kubernetes clusters.

<!-- truncate -->

## Added

- **Disks** — The creation wizard offers a new source, **Copy of a disk**, which creates a disk with the content of a disk of the project and leaves that disk untouched. The size is prefilled with the size of the source, which is its minimum; encryption is enforced when the source is encrypted. A disk mounted by a running instance, or already being copied, stays in the list, greyed out, with the reason. The **Copy** action in the disk list, and **Copy disk** on the page of a disk, open the wizard on that disk. A copy shows **Copy of** followed by the name of its source.

- **VM instances** — A VM whose disk is being copied cannot start: the console explains it, names the disk and its copy, and asks to try again once the copy is finished.

- **Kubernetes** — The page of a cluster shows its **Public IPs**: the address of each LoadBalancer Service, with its ports, copied in one click.

## Changed

- **Dashboard** — The month's usage is now computed by the platform at catalogue price, instead of being estimated by the console. Each disk is counted once, and amounts follow the format of your language.

- **Resource creation** — Prices shown in the creation wizards follow the format of your language. The cost estimate of a disk no longer includes the Windows licence, billed with the instance.

- **Header** — A **Documentation** link opens this documentation in the console language, next to the link to support. Theme, language and billing currency are now set from the account menu. The feedback button is removed: support stays reachable from the header.

- **Organizations and projects** — The members of an organization and of a project are sorted by email address.
