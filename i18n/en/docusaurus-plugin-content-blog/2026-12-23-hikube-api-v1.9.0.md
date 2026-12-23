---
title: Hikube API v1.9.0
authors: [hikube]
tags: [release]
---

This release lets you declare the Windows licence of a disk, encrypts managed databases and Kubernetes clusters at rest, and reports a Kubernetes cluster as ready only once its nodes have joined it. It also announces upcoming changes for Windows instances created from a custom image.

<!-- truncate -->

## Added

- **Disks** — `POST /disk/v1alpha1/projects/{projectId}/disks` accepts `windowsLicense` for a disk created from a custom Windows image: `hikube` for the licence provided by Hikube, `byol` if you hold your own licence. A Windows image of the catalogue is always `hikube`. A copy keeps the licence of its source. New error code: 30110 (unknown value, disk that is not Windows, or `byol` on a catalogue image).

- **Disks** — Responses contain `os` (`linux`, `windows`, or empty for a data disk) and `windowsLicense`. A Windows disk whose licence was never declared reads `hikube`; this changes nothing to its billing.

- **Databases** — PostgreSQL, MariaDB, MongoDB, Redis and RabbitMQ accept `encrypted` at creation, to encrypt their storage at rest. The choice is final: sending it in an update returns an error.

- **Kubernetes** — `encrypted`, when creating a cluster, encrypts at rest the disks of its nodes and, by default, the volumes created without a storage class. The choice is final (code 70210 on update).

- **Kubernetes** — Each node group returns `joinedNodes`, the number of nodes that have joined the cluster. Read it only when `joinedNodesKnown` is `true`.

## Changed

- **Kubernetes** — A cluster is `ready` only once each group has reached its minimum number of nodes and its essential components are installed. Until then it is `provisioning`, then `error` if the situation lasts. `statusDetail.reason` gives the cause: `nodes_not_joined`, `nodes_replacing` or `addon_failed`. A cluster without any node, reported `ready` until now, no longer is.

## Fixed

- **Billing** — The usage of a project could be underestimated when the size of a resource had changed during the month. It is now computed day by day.

- **Backups** — A restored instance can be modified again after the restore. The fix applies to restores started from this version on.

- **VM instances** — An instance starting for the first time is no longer reported `stopped` for a short moment.

## Deprecated

- **Disks** — Creating a disk from a custom Windows image without `windowsLicense` is still accepted for now, and will be refused in an upcoming version. Send `hikube` or `byol` from now on.

:::warning Upcoming changes for Windows instances
In an upcoming version, the licence of an instance will follow that of its system disk:

- an instance started on an imported disk declared `hikube` will use the licence provided by Hikube, which will be billed. With `byol`, or without a declaration, it will not be;
- replacing the system disk of a stopped instance may change its licence, and therefore its billing, at the next start;
- when a creation gives both an image and an existing system disk, the disk will decide the licence, no longer the image;
- imported Windows instances will get a TPM and persistent UEFI variables, like those of the catalogue;
- an instance type too small for Windows will be refused on update.

If you use your own licence, declare `byol` when you create your disks.
:::
