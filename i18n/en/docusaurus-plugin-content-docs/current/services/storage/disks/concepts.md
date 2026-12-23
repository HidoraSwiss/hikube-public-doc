---
sidebar_position: 2
title: "Concepts — Disks"
sidebar_label: Concepts
description: "Understand Hikube disks: persistent block volumes, statuses, disk source, replication, encryption, size and project quota, and the limits of the service."
---

# Concepts — Disks

## Architecture

A Hikube disk is a **persistent block volume** belonging to a **project**. It consumes the project's **storage** quota and can be attached to a virtual machine in the same project.

```mermaid
stateDiagram-v2
    [*] --> EnCreation: Create the disk
    EnCreation --> Telechargement: system disk (image) or copy
    EnCreation --> Pret: empty disk
    Telechargement --> Pret: image imported or copy finished
    Pret --> EnCoursUtilisation: attached to a VM
    EnCoursUtilisation --> Pret: detached (or VM deleted)
    Pret --> [*]: Delete
    EnCreation --> Erreur
    Telechargement --> Erreur

    EnCreation: Creating
    Telechargement: Downloading (%)
    Pret: Ready
    EnCoursUtilisation: In Use
    Erreur: Error
```

---

## Terminology

| Term | Description |
|------|-------------|
| **Disk** | Persistent block storage volume, managed from the **Infrastructure** → **Disks** menu. |
| **Empty Disk** | Raw data disk, to format and mount in the VM (shown as **Data Disk** in the list). |
| **System Disk** | Disk created from a system image, usable as the boot disk of a VM. |
| **Copy of a disk** | New disk with the content of a disk of the project, which stays untouched. |
| **Cloud image** | Operating system image from the Hikube catalog, chosen by OS and version. |
| **Custom image** | ISO or QCOW2 image imported from an HTTPS URL that you provide. |
| **Replication** | Copy of the disk data across several nodes, in synchronous or asynchronous mode. |
| **Encryption (LUKS)** | Encryption of data at rest on the disk. |
| **Attached to** | VM currently using the disk. |

---

## Statuses

| Status | Meaning |
|--------|---------|
| **Creating** | The disk is being provisioned |
| **Downloading** | The image of a system disk is being imported, or the content of another disk is being copied; progress is shown as a percentage |
| **Ready** | The disk is provisioned and not attached to any VM |
| **In Use** | The disk is attached to a VM |
| **Error** | The image download or the provisioning failed |
| **Unknown** | The disk status could not be determined yet |

---

## Disk source

The **Source** step of the wizard offers three choices:

- **Empty Disk**: "Raw storage space that can be formatted and mounted on a virtual machine."
- **System Disk**: "A disk containing a pre-installed operating system." You then choose an image in **OS Image / Source**:
  - a **cloud image** from the catalog (OS, then **Version**);
  - or **Custom Image**: an **Image URL (ISO/QCOW2)**. The URL must use HTTPS; private or local IP addresses are rejected.
- **Copy of a disk**: "A new disk with the content of a disk of the project, which stays untouched." See [Copy a disk](./how-to/copy-disk.md).

:::note Minimum size by image
A system disk must be at least **40 GB** for Oracle Linux and **28 GB** for Windows Server; 20 GB is enough for the other images. The console raises the size to that minimum when you pick the image. The Windows license is not part of the estimated cost of the disk: see [Windows license](#windows-license).
:::

---

## Replication

| Mode | Label | Behavior | RTO | RPO |
|------|-------|----------|-----|-----|
| Asynchronous | **Asynchronous Replication** (Recommended) | Deferred replication: if several nodes fail simultaneously, a small amount of recent data may be lost | < 5 min | < 5 min |
| Synchronous | **Synchronous Replication** | Real-time replication across several nodes: minimal data loss in case of failure | < 5 min | < 1 min |

**Asynchronous Replication** is selected by default.

---

## Encryption

The **Disk Encryption** toggle enables **LUKS** encryption of data at rest. An encrypted disk is flagged with the **Encrypted** badge in the list and uses a different rate.

:::warning Options set at creation
The source, replication and encryption are chosen at creation. Only the **size** of a disk can be changed afterwards, and only upwards. To change the replication or encrypt existing data, [copy the disk](./how-to/copy-disk.md) with the options you want.
:::

---

## Windows license

A Windows system disk carries a license, chosen when it is created:

| Disk source | License |
|-------------|---------|
| Windows image of the catalog | **Hikube licence**, no choice to make |
| Custom Windows image | Your choice: **Hikube licence** or **Your own licence** |
| Copy of a Windows disk | That of the copied disk |

- **Hikube licence**: Hikube provides the license. It is billed per vCPU of the VM that boots from the disk.
- **Your own licence**: you declare that you hold a license for this Windows. Hikube does not bill it.

The disk page shows its **System** and its **Windows licence**. This choice cannot be changed in the console: to change it, [contact support](mailto:support@hidora.io).

:::note Imported disks
A disk imported before this choice existed is shown with the **Hikube licence**, but it is not billed as long as nobody has declared it. To declare it, [contact support](mailto:support@hidora.io).
:::

The license of the system disk is also that of the VM: see [Windows license of a VM](../../compute/concepts.md#windows-license).

---

## Size and quota

- Minimum size: **20 GB**; for a system disk, 40 GB with Oracle Linux and 28 GB with Windows Server.
- The size is limited by the project's **storage quota**; the wizard displays the **Estimated project usage** gauge.
- A disk can be **expanded**, never shrunk (see [Resize a disk](./how-to/resize.md)).

---

## Pricing

The wizard displays an **Estimated Cost**: the rate per GB per month, and the monthly cost of the disk. The rate depends on encryption. It does not include the Windows license, billed per vCPU of the VM that boots from the disk.

---

## Limits

| Parameter | Value |
|-----------|-------|
| Disk name | 3 to 16 characters: lowercase letters, digits and hyphens; starts with a letter, ends with a letter or a digit |
| Size | From 20 GB, within the limit of the project's storage quota |
| Attachment | A single VM at a time |
| Size reduction | Not supported |

---

## Further reading

- [Quick start](./quick-start.md): create a disk and use it in a VM
- [Attach a disk to a VM](./how-to/attach-to-vm.md)
- [Create a system disk from an image](./how-to/create-from-image.md)
- [Copy a disk](./how-to/copy-disk.md)
