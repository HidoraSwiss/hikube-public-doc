---
title: Hikube API v1.7.2
authors: [hikube]
tags: [release]
---

This patch release lists the instances attached to a subnet, with their address. Backup plans stay in place during platform maintenance operations, and the description of the `status` field gives the closed list of its values.

<!-- truncate -->

## Added

- **Network** — `GET /network/v1alpha1/projects/{projectId}/vpcs/{vpcName}/subnets/{subnetName}/members` lists the members of a subnet: for each attached instance, its identifier, its name and its IPv4 address on this subnet. The address stays empty while the instance is stopped or starting. The list is paginated (100 items by default, 500 at most) and sorted by name.

## Changed

These changes modify an existing behavior of the API.

- **Resource status** — The `status` field of buckets, disks, instances, Kubernetes clusters, managed databases, VPCs and projects now declares the closed list of its values in the OpenAPI description. The values do not change. A new value will be announced in the changelog before it is returned.

## Fixed

- **Backups** — A backup plan could disappear during a platform maintenance operation. Plans now stay in place.

- **VM instances** — An instance whose virtual machine cannot be read yet returns the status `unknown` instead of an empty string.

- **Authorization** — A malformed project or organization identifier is refused with a 403 error instead of a 500 error. Without rights on a suspended organization, the response is now the same 403 error as for an unknown organization.
