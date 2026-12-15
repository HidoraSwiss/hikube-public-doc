---
title: "How to copy a disk"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to copy a disk

A **copy** is a new disk with the content of a disk of the same project, which stays untouched. It is useful, for example, to test an update on a copy of your data, or to encrypt a plain disk and change its replication, two options set at creation.

## Prerequisites

- A **disk** with the **Ready** status, or attached to a **stopped** VM
- Available storage quota of at least **twice the size of the copy**: the disk uses twice its size during the copy, then goes back to its size
- For the **API** tab: a project `admin` API key and the `HIKUBE_API`, `HIKUBE_API_KEY` and `PROJECT_ID` variables (see [Set up the environment](../../../../api/quick-start.md#environnement)); the examples use `curl` and `jq`

## What the copy keeps

| Item | On the copy |
|------|-------------|
| **Content** | Identical to the copied disk |
| **Size** | At least that of the copied disk, plus 1 GiB to encrypt the copy of a plain disk |
| **Encryption** | Required if the copied disk is encrypted; your choice otherwise |
| **Replication** | Your choice, whatever the replication of the copied disk |

## Steps

### 1. Stop the VM that uses the disk

A disk mounted by a running VM cannot be copied. If **Attached to** shows a VM, stop it first. You do not need to detach the disk.

### 2. Create the copy

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Open **Infrastructure** → **Disks**. In the disk's actions menu, choose **Copy**, or open its page and click **Copy disk**. The creation wizard opens with this disk as the source.
2. In the **General** step, enter the **Disk Name**.
3. In the **Source** step, **Copy of a disk** is selected, with the **Disk to copy**. A disk that cannot be copied for now is greyed out, with the reason.
4. In the **Configuration** step, adjust the size, replication and encryption if needed. The **Project usage while copying** gauge counts twice the size of the disk.
5. In the **Summary** step, check the source, then click **Create disk**.

</TabItem>
<TabItem value="api" label="API">

Create a disk, naming the disk to copy in `data.disk.name`:

```bash
curl -sS -X POST "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "data01copy",
    "asyncReplication": true,
    "data": {"disk": {"name": "data01"}}
  }'
```

- `data.disk.name`: disk of the same project; do not send it together with `data.image`;
- `size`: optional; without it, the copy takes the smallest possible size;
- `encrypted`: `true` to encrypt the copy of a plain disk; no effect if the copied disk is already encrypted;
- `asyncReplication`: without this field, replication is synchronous.

</TabItem>
</Tabs>

### 3. Follow the copy

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

The disk goes through **Creating**, then **Downloading** with the progress as a percentage, and finally **Ready**. The list shows **Copy of** followed by the name of the copied disk.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/disk/v1alpha1/projects/$PROJECT_ID/disks/data01copy" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq '{name, size, status, downloadProgress, data}'
```

`status` goes from `provisioning` to `downloading`, then to `ready`.

</TabItem>
</Tabs>

:::warning VM stopped during the copy
The VM of the copied disk cannot start until the copy is finished (code `20211` with the API). Start it once the copy is **Ready**.
:::

## Use the copy

Attach the copy to a VM like any data disk (see [Attach a disk to a VM](./attach-to-vm.md)).

:::note Copy of a system disk
The console does not offer a copy as **System Disk (Boot)**. To start a new VM on the copy of a system disk, create the VM with the API: put the copy first in `disks` and give in `image` the image of the original disk.
:::

## Copy refused

| Reason | API code | Action |
|--------|----------|--------|
| The disk is mounted by a running VM | `30203` | Stop the VM |
| The disk is not ready | `30204` | Wait until it is **Ready** |
| The disk is being deleted | `30205` | Choose another disk |
| The disk is already being copied | `30206` | Wait for that copy to finish: only one copy of a disk can run at a time |
| The storage quota is not enough | `30202` | Free storage or increase the quota: twice the size of the copy is needed |
| The requested size is too small | `30102` | Request at least the size of the copied disk, plus 1 GiB to encrypt a plain disk |

## Further reading

- [Concepts](../concepts.md)
- [Resize a disk](./resize.md)
- [API error codes](../../../../api/errors.md)
