---
sidebar_position: 2
title: "Concepts — Redis"
sidebar_label: Concepts
description: "Understand Redis on Hikube: master and replica architecture, failover driven by Redis Sentinel, on-disk persistence, authentication and network access."
---

# Concepts — Redis

## Architecture

Redis on Hikube is a managed service. Each cluster created from the console is a master-replicas set, supervised by **Redis Sentinel** for automatic failover. It belongs to a **project** and consumes that project's quotas.

```mermaid
graph TB
    subgraph "Hikube console"
        UI[Project → DB & Messaging → Redis]
    end

    subgraph "Redis cluster"
        M[Master - R/W]
        R1[Replica 1 - RO]
        R2[Replica 2 - RO]
    end

    subgraph "Redis Sentinel"
        S1[Sentinel 1]
        S2[Sentinel 2]
        S3[Sentinel 3]
    end

    UI -->|creation / modification| M
    M -->|replication| R1
    M -->|replication| R2
    S1 -.->|monitoring| M
    S2 -.->|monitoring| M
    S3 -.->|monitoring| M
```

---

## Terminology

| Term | Description |
|------|-------------|
| **Redis Cluster** | Managed instance created from the console, made up of a master and any replicas. |
| **Project** | Isolated space that groups your resources and carries the quotas. |
| **Master** | Main instance that accepts reads and writes. |
| **Replica** | Read-only instance, synchronized from the master. |
| **Sentinel** | Supervision process that detects master failures and orchestrates automatic failover. |
| **Preset** | Resource template (CPU, memory) allocated to each node of the cluster. |
| **Public network** | Option (also called **External access**) that exposes the cluster on the Internet through a public IP address. |
| **Authentication** | Access protection with a cluster-wide password. |

---

## High availability with Sentinel

Redis Sentinel provides high availability by:

1. **Monitoring** the master and the replicas continuously
2. **Detecting** a master failure by consensus among Sentinels
3. **Promoting** a replica to new master automatically
4. **Reconfiguring** the other replicas to follow the new master

```mermaid
sequenceDiagram
    participant S1 as Sentinel 1
    participant S2 as Sentinel 2
    participant S3 as Sentinel 3
    participant M as Master
    participant R1 as Replica

    S1->>M: PING
    M--xS1: Timeout (failure)
    S1->>S2: Master down?
    S1->>S3: Master down?
    S2-->>S1: Yes
    S3-->>S1: Yes
    Note over S1,S3: Quorum reached
    S1->>R1: Promotion
    Note over R1: New master
```

The **Number of replicas** is chosen at creation (from 1 to 8).

:::tip
Automatic failover works from **2 replicas**: three sentinels are always deployed and form the quorum. Choose **3 replicas** or more for production, to tolerate more failures.
:::

:::warning
A standalone (1 replica) cannot become a cluster after creation, nor the reverse ("The mode cannot be changed after creation"). A cluster can have between 2 and 8 replicas: see [Change resources](./how-to/scale-resources.md).
:::

---

## Persistence

Each node has a persistent volume whose capacity is set by the **Volume size (GB)** field ("Storage capacity allocated to each node in the cluster"). Redis writes its data to disk through its native mechanisms, which lets the data survive restarts.

---

## Authentication

The **Enable authentication** option is on by default in the wizard:

- **Enabled**: a password is generated at creation and displayed only once, together with the `default` user. You can renew it at any time from the **Security** section of the cluster page (**Rotate password**).
- **Disabled**: the cluster accepts connections without a password. Avoid this, especially with the public network enabled.

The option can still be changed after creation, from **Edit**. An authentication change, like a password rotation, only applies to the Redis servers after a [cluster restart](./how-to/restart-cluster.md): until then, they keep their previous configuration.

Redis on Hikube does not expose multi-user management (ACL) in the console: access relies on this cluster-wide password.

---

## Network access

- **Internal host**: always assigned, shown in the **Internal** zone of the **Connection** section. It points to the master and is reachable from the VMs and Kubernetes clusters of the same project, not from another project or from the Internet.
- **Public network disabled** (default, "Private" in the summary): the cluster is not exposed on the Internet. The **External** zone shows **Disabled**.
- **Public network enabled** ("Public"): the platform assigns a public IP address, displayed in the **External** zone. It gives access to the master on the standard Redis port, `6379`, and follows the master after a failover.

---

## Presets

The **Preset** defines the capacity allocated to **each node** of the cluster. Presets are the [virtual machine](../../compute/overview.md) sizes of the `u1`, `s1` and `m1` series: a preset has the same resources as the VM of the same name. The list displayed by the wizard is authoritative:

| Preset | CPU | Memory |
|--------|-----|--------|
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

The wizard does not preselect any preset: choose one to continue. Each option shows its resources, for example “u1.medium — 1 CPU / 4Gi”. If the list cannot be loaded, the wizard displays “The preset list could not be loaded. Try again later or contact support.”

A cluster created with a former preset (`nano`, `micro`, `small`, `medium`, `large`, `xlarge` or `2xlarge`) keeps it and runs as before: the **Edit** form shows it as is and saves it unchanged. If a cluster's resources were set outside its preset, the form says so with the mention “(override)”.

The preset's memory caps the size of the dataset Redis can keep in memory. Custom CPU/memory resources are not offered in the console; contact support.

---

## Quotas and cost

The wizard displays the **Estimated cost** and the cluster's impact on the project quotas. If the cluster exceeds the available quotas, the **Next** button stays disabled.

Besides the replicas, the quota counts the cluster's three sentinels, each with the CPU and memory of the chosen preset, without storage: a 3-replica cluster therefore reserves 6 times the CPU and memory of its preset.

| Parameter | Value |
|-----------|-------|
| Replicas | 1 to 8 |
| Volume size | 1 to 4,096 GB per node, within the project quota; increase only after creation |
| Encryption at rest (LUKS) | Optional, at creation only; the cluster page shows whether it is enabled |
| Redis databases | Logical database `0` by default |

---

## Further reading

- [Overview](./overview.md): service presentation
- [Quick start](./quick-start.md): create your first cluster
