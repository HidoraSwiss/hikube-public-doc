---
sidebar_position: 6
title: "FAQ — Redis"
sidebar_label: FAQ
description: "Answers to common questions about Redis on Hikube: how Sentinel works, persistence, authentication, lost password, scaling, connecting and ACLs."
---

# FAQ — Redis

### How does Redis Sentinel work on Hikube?

Redis on Hikube is deployed with a **Redis Sentinel** architecture for high availability:

- **Redis Sentinel** monitors the Redis instances and performs an **automatic switchover** (failover) if the master fails.
- A **quorum** of sentinels decides on the failover. Three sentinels are always deployed, whatever the number of Redis replicas: switchover works from **2 replicas**.
- Sentinels count against the project quotas (CPU and memory, at the size of the cluster's preset).
- The host in the **Internal** zone, like the address in the **External** zone, follows the master: after a switchover, it automatically points to the new master, with no change of address.

:::tip
In production, choose at least 3 replicas at creation: a standalone cannot become a cluster afterwards.
:::

### Which presets are available?

The **Preset** sets the CPU and memory of each node. Presets are the [virtual machine](../../compute/overview.md) sizes of the `u1`, `s1` and `m1` series: a preset has the same resources as the VM of the same name. The list displayed by the wizard is authoritative:

| **Preset** | **CPU** | **Memory** |
|------------|---------|------------|
| `u1.medium` | 1 | 4Gi |
| `u1.large` | 2 | 8Gi |
| `u1.xlarge` | 4 | 16Gi |
| `u1.2xlarge` | 8 | 32Gi |
| `u1.4xlarge` | 16 | 64Gi |
| `u1.8xlarge` | 32 | 128Gi |
| `s1.small` | 1 | 2Gi |
| `s1.medium` | 2 | 4Gi |
| `s1.large` | 4 | 8Gi |
| `s1.xlarge` | 8 | 16Gi |
| `s1.2xlarge` | 16 | 32Gi |
| `s1.4xlarge` | 32 | 64Gi |
| `m1.large` | 2 | 16Gi |
| `m1.xlarge` | 4 | 32Gi |
| `m1.2xlarge` | 8 | 64Gi |
| `m1.4xlarge` | 16 | 128Gi |
| `m1.8xlarge` | 32 | 256Gi |

It can be changed after creation from **Edit**.

### Does Redis persist data?

Yes. Each node has a persistent volume (**Volume size (GB)**) to which Redis writes its data through its native mechanisms. The data survives restarts.

### What is the "Enable authentication" option for?

When enabled (the default), it protects the cluster with an automatically generated password, displayed only once at creation together with the `default` user. This password is required for every connection.

:::warning
Always keep authentication enabled, especially if the public network is enabled.
:::

### I lost the password. How can I recover it?

It cannot be read back. Generate a new one from the **Security** section of the cluster page (**Rotate password**), then restart the cluster: the new password is only accepted after this restart. See [Renew the password](./how-to/rotate-password.md).

### I enabled authentication, but Redis still accepts connections without a password. Why?

Enabling or disabling authentication on an existing cluster, like renewing its password, is saved immediately but only applies to the Redis servers after the cluster restarts. While the cluster page shows the **Restart required** banner, click **Restart now**. The cluster is unreachable for about a minute. See [Restart a cluster](./how-to/restart-cluster.md).

### How do I scale Redis?

- **Vertically**: change the **Preset** and the **Volume size (GB)** via **Edit**. See [Change resources](./how-to/scale-resources.md).
- **Horizontally**: a cluster can have between 2 and 8 replicas, set from **Edit**. A standalone stays so; to change mode, [contact support](mailto:support@hidora.io).

### How do I connect to Redis?

With the public network enabled, use the address in the **External** zone (**Connection** section of the cluster page) on port `6379`:

```bash
REDISCLI_AUTH='<password>' redis-cli -h <host> -p 6379 ping
```

From a VM or a Kubernetes cluster of the project, use the host in the **Internal** zone, with or without the public network. It also follows the master.

### Can I create several Redis users (ACL)?

No, the console does not offer Redis user management: access relies on a cluster-wide password.
