---
title: Hikube Console v1.7.0
authors: [hikube]
tags: [release]
---

This release encrypts managed databases and Kubernetes clusters at rest, lets you choose the Windows licence of a disk, and explains why a Kubernetes cluster is not ready.

<!-- truncate -->

## Added

- **Databases and Kubernetes** — The **Enable encryption at rest (LUKS)** option of the creation wizards encrypts the data of a PostgreSQL, MariaDB, MongoDB, Redis or RabbitMQ database. For a Kubernetes cluster, it encrypts the disks of the nodes and, by default, the volumes created without a storage class. It cannot be changed after creation.

- **Disks** — For a custom image, the wizard asks for the **Image system**, Linux or Windows, then the **Windows licence**: **Hikube licence** or **Your own licence**. The system and the licence of a disk are then shown on its page.

- **Kubernetes** — When a cluster is not ready, the list and the cluster page give the cause, for example **Waiting for nodes** or **Quota reached**, and what to do.

## Changed

- **Kubernetes** — The number of nodes shown is that of the nodes that have actually joined the cluster, with the autoscaling range, instead of the sum of the minimums.

## Fixed

- **Readability** — Texts that were too pale in the light theme are easier to read, on the dashboard, in the sidebar and in the menus.

- **Resource creation** — Creation pages no longer scroll into empty space below their content.
