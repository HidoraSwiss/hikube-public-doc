---
title: "How to scale a cluster's resources — MariaDB"
sidebar_label: "How to scale a cluster's resources"
sidebar_position: 2
---

# How to scale a cluster's resources

This guide explains how to adjust an existing MariaDB cluster from the [Hikube console](https://console.hikube.cloud): preset (CPU and memory), disk size, number of replicas, version and external access.

## Prerequisites

- An existing **MariaDB** cluster in your project
- Sufficient project quotas for the new configuration

## What can be changed

| Parameter | Can be changed after creation |
|-----------|---------------------------|
| **MariaDB Version** | Yes, to a higher version only |
| **Disk size (GB)** | Yes, upwards only |
| **External access** | Yes |
| **Preset** | Yes, the instances restart |
| **Number of replicas** | From 2 to 8 for a cluster. A standalone (1 replica) stays so: "The mode cannot be changed after creation" |

To switch from a standalone to a cluster, or the reverse, create a new cluster or [contact support](mailto:support@hidora.io).

## Steps

### 1. Open the edit form

1. Open **DB & Messaging** → **MariaDB**.
2. Open the cluster, then click **Edit** (or use **Actions** → **Edit** in the list).

The **Edit MariaDB cluster** page displays the **Cluster settings** card and the impact on the project quotas.

### 2. Adjust the parameters

- **Preset**: choose the new size (CPU and memory of each node).
- **Disk size (GB)**: enter the new capacity, at least equal to the current size. A lower value displays "The disk size cannot be reduced: N GB minimum." and is not saved.
- **MariaDB Version**: select the target version. The form only offers the current version and the higher versions: MariaDB does not support downgrades.
- **Number of replicas**: on a cluster, choose from 2 to 8 nodes. The field is greyed out on a standalone.
- **External access**: enable or disable exposure on the public Internet.

When you change the version or the preset, the warning "The cluster instances will restart" is displayed: the change restarts the cluster instances as soon as you save. An upgraded version cannot be downgraded. Plan it outside peak hours.

### 3. Save

Click **Save**. The "Cluster updated" message confirms the change. If the new configuration exceeds the project quotas, the button stays disabled.

:::note
The API applies the same rules: a version lower than the current one is refused with code `110203`, a disk size smaller than the current one with code `110204`.
:::

:::tip
Increase the disk size before it is full. To measure the space used per database:

```sql
SELECT table_schema, ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS size_mb
FROM information_schema.tables
GROUP BY table_schema;
```
:::

## Verification

The cluster page shows the new values in the **MariaDB Version**, **Replicas**, **Allocated Size** and **Preset** cards, and the **External Access** state in the **Connection and network** card.

## Going further

- [MariaDB concepts](../concepts.md): replication, presets, network access
- [Manage users and databases](./manage-users-databases.md)
