---
title: "How to activate Windows on a VM"
description: "Check that Windows is activated on a Hikube VM, activate it with the Hikube licence from your own image, or use your own license."
---

# How to activate Windows on a VM

What to do depends on the image and on the license of the system disk:

| System disk | Activation |
|-------------|------------|
| Windows image of the catalog | Automatic, nothing to do |
| Your image, **Hikube licence** | Against the Hikube activation service, set up once |
| Your image, **Your own licence** | With your key |

The license of the system disk also decides what is billed: see [Windows license](../concepts.md#windows-license).

Run the commands of this page in the VM, in a command prompt opened as administrator.

## Check the activation

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /dlv
```

**Expected result:** the **License Status** line reads **Licensed**.

On a new VM, the activation can take a few hours: Windows retries by itself every 2 hours. Once activated, it renews its activation automatically as long as the VM runs.

## Activate your image with the Hikube licence

### Prerequisites

- A system disk declared **Hikube licence**
- A volume edition of Windows Server. An evaluation version cannot be activated: convert it first

### Steps

1. Find the public key of your edition in the [Microsoft list](https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys). This key is not a license: it tells Windows to activate against an activation service.
2. Install it, then set the address of the Hikube service:

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <public-key-of-your-edition>
cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.hikube.cloud:1688
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

3. [Check the activation](#check-the-activation).

`kms.hikube.cloud` only answers Hikube VMs under the Hikube licence.

## Use your own license

The system disk must be declared **Your own licence** when it is created. Hikube then does not bill the license, and the VM has no access to the Hikube activation service.

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <your-key>
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

The VM must be able to reach the Internet, or your own activation server.

:::note Catalog images
The Windows images of the catalog are always under the Hikube licence. To use your license, [create a disk from your image](../../storage/disks/how-to/create-from-image.md).
:::

## Windows does not activate

| Symptom | Likely cause | Solution |
|---------|--------------|----------|
| Error `0xC004F074`, or no answer | The VM does not reach the activation service | Check that the system disk is under the **Hikube licence** and that the address is `kms.hikube.cloud:1688` |
| The same error on a VM connected to a VPC | The default route of Windows goes through the VPC | Set the default route through the interface of the default network |
| Error `0xC004F038` | The activation service cannot answer yet | [Contact support](mailto:support@hidora.io) |

## Further reading

- [Create a Windows VM](./install-windows-vm.md)
- [Windows license of a disk](../../storage/disks/concepts.md#windows-license)
