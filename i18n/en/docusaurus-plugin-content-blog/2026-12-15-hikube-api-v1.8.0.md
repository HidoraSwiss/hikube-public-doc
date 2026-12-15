---
title: Hikube API v1.8.0
authors: [hikube]
tags: [release]
---

This release creates a disk as a copy of a disk of the project, returns the priced usage of a project over a month, and gives the public addresses of a Kubernetes cluster. Resource lists can now be read page by page.

<!-- truncate -->

## Added

- **Disks** — `POST /disk/v1alpha1/projects/{projectId}/disks` accepts `data.disk.name` to create a disk as a copy of a disk of the same project, instead of `data.image`. The copy keeps the operating system and the encryption of its source; its replication mode is the one requested. It can be larger than its source, never smaller: without `size`, it takes the size of the source (plus 1 GiB to encrypt the copy of a plain disk). While it is copied, the disk is `provisioning`, then `downloading` with `downloadProgress`, and it uses twice its size of the project's storage quota. New error codes: 30106 (image and disk sent together, or invalid name), 30107 (source disk not found in the project), 30203 (source disk mounted by a running instance: stop it first), 30204 (source disk not ready), 30205 (source disk being deleted), 30206 (source disk already being copied).

- **VM instances** — An instance does not start while one of its disks is being copied: create, start and restart return the code 20211, and succeed once the copy is ready.

- **Billing** — `GET /billing/v1alpha1/projects/{projectId}/usage?currency=CHF&period=2026-12` returns the usage of a project at catalogue price over a calendar month (UTC): a total, an amount per category (instances, databases, Kubernetes, GPU, licences, network, block storage, object storage) and one line per resource. For the current month, the response also gives a projection to the end of the month at the rate of the last hour. It is not an invoice: no plan, discount or fee is applied. `currency` is `CHF` or `EUR`; `period` is empty for the current month, and covers at most the last 12 months, starting from November 2026. New error codes: 170101 (invalid period) and 170500 (usage temporarily unavailable).

- **Kubernetes** — A cluster returns `loadBalancers`: one entry per Service of type LoadBalancer created in the cluster, with its public IPv4 address, its namespace, its name and its ports. An address stays the same as long as its Service exists.

- **Pagination** — The lists of Kubernetes clusters, buckets and their users, VPCs and subnets, managed databases (PostgreSQL, MariaDB, MongoDB, Redis, RabbitMQ) and their users, databases and vhosts accept `pageSize` (500 at most) and `pageToken`, and return `nextPageToken`. Without either parameter, the whole list is returned as before.

## Changed

- **Billing** — Object storage prices apply per decimal gigabyte (10⁹ bytes) stored, licence prices per vCPU of the instance. The amounts do not change: only the descriptions are clarified.

## Removed

- **VM instances** — The openSUSE Leap 15.6 image, at end of life, is no longer offered for new instances. Existing instances keep running. Use openSUSE Leap 16.0 for new instances.
