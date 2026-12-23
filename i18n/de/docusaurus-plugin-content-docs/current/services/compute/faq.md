---
sidebar_position: 6
title: "FAQ — Virtuelle Maschinen"
sidebar_label: FAQ
description: "Antworten auf häufige Fragen zu Hikube-VMs: verfügbare Images, Wahl des Instanztyps, Festplatten, SSH-Zugang, cloud-init, Firewall und VNC-Konsole."
---

# FAQ — Virtuelle Maschinen

### Was ist der Unterschied zwischen aktivierter und deaktivierter Firewall?

| | **Enable Firewall** angehakt | Firewall nicht angehakt |
|---|---|---|
| **Offene Ports auf der öffentlichen IP** | Nur die **Allowed Ports** | Alle |
| **Sicherheit** | Reduzierte Angriffsfläche | Firewall im Betriebssystem zu konfigurieren (ufw, firewalld, nftables) |
| **Anwendungsfall** | Produktion, gezielte Dienste | VPN, Gateway, Protokolle mit dynamischen Ports |

Die Ports lassen sich jederzeit über die Detailseite > **Edit** > **Network & Security** ändern. Siehe [Netzwerk konfigurieren](./how-to/configure-network.md).

---

### Welche Images sind verfügbar?

AlmaLinux, CentOS Stream, CloudLinux, Debian, openSUSE, Oracle Linux, Rocky Linux, Ubuntu und Windows Server. Die Einzelheiten zu den Versionen finden Sie in der [Übersicht](./overview.md#betriebssysteme); maßgeblich ist die im Schritt **Storage** des Assistenten angezeigte Liste.

---

### Kann ich mein eigenes Image verwenden?

Ja, in zwei Schritten: Erstellen Sie zuerst im Menü **Disks** eine Disk aus der URL Ihres Images (ISO oder QCOW2, über HTTPS). Wählen Sie dann im VM-Erstellungsassistenten **Existing** für die **System Disk (Boot)** und wählen Sie diese Disk aus. Im VM-Assistenten weist die Karte **Custom Image** darauf hin: „Create a disk first, then use it here.“ Siehe [System-Disk aus einem Image erstellen](../storage/disks/how-to/create-from-image.md). Bei einem Windows-Image bestimmt die auf der Disk angegebene Lizenz die Abrechnung: siehe [Windows-Lizenz](./concepts.md#windows-lizenz).

---

### Wie wähle ich meinen Instanztyp?

| Serie | Bezeichnung | Verhältnis | Anwendungsbeispiel |
|-------|---------|-------|-----------------|
| `s1` | **Standard (S)** | 1:2 | Entwicklung, Tests |
| `u1` | **Universal (U)** | 1:4 | Webserver, Anwendungen |
| `m1` | **Memory (M)** | 1:8 | Datenbanken, Caches |

Zum Beispiel bietet `u1.xlarge` 4 vCPU und 16 GB RAM. Der Instanztyp kann später über **Edit** geändert werden; die Änderung wird beim nächsten Neustart der VM wirksam.

---

### Wie füge ich eine zusätzliche Disk hinzu?

Bei der Erstellung klicken Sie im Schritt **Storage** auf **Add a disk**. Bei einer bestehenden VM öffnen Sie die Detailseite, klicken auf **Edit**, dann im Abschnitt **Storage** auf **Add a disk** und anschließend auf **Save**. Die Disk erscheint erst nach dem nächsten Neustart in der VM: Klicken Sie auf **Restart**. Die vollständige Anleitung, einschließlich der Formatierung im Betriebssystem, finden Sie [hier](./how-to/attach-extra-disk.md).

---

### Wie erreiche ich eine VM ohne öffentliche IP?

Über ihre **mgmt**-IP, angezeigt im Bereich **Internal** des Abschnitts **Network & Security**: Sie ist von den anderen Ressourcen desselben Projekts aus erreichbar, zum Beispiel von dessen anderen VMs, und der Block **SSH Connection** verwendet sie, wenn die VM keine öffentliche IP hat. Aus dem Internet oder aus einem anderen Projekt aktivieren Sie **Public IPv4 Address**. Siehe [Die Adressen einer VM](./how-to/configure-network.md#die-adressen-einer-vm).

---

### Wie verbinde ich mich per SSH?

1. Fügen Sie Ihren öffentlichen Schlüssel unter **Authorized SSH keys** hinzu (Schritt **Network** des Assistenten oder **Edit** > **Advanced Configuration** > **SSH Keys**).
2. Lassen Sie **Public IPv4 Address** aktiviert und den Port **SSH (22)** erlaubt.
3. Kopieren Sie den Befehl aus dem Block **SSH Connection** auf der Detailseite und ergänzen Sie Ihren privaten Schlüssel:
   ```bash
   ssh -i ~/.ssh/ma-cle ubuntu@<public-ip>
   ```

Standardbenutzer je nach Image:

| Image | Benutzer |
|-------|-------------|
| Ubuntu | `ubuntu` |
| Debian | `debian` |
| Rocky Linux | `rocky` |
| AlmaLinux | `almalinux` |
| CentOS Stream, CloudLinux | `cloud-user` |
| Oracle Linux | `opc` |
| openSUSE | `opensuse` |
| Windows Server | `Hikube` (RDP-Verbindung) |

Der tatsächliche Benutzer wird auf der Detailseite unter **System Image** angezeigt. Bei einer VM mit benutzerdefiniertem Image ist er nicht bekannt: Die Seite zeigt „not available“ an, und der Block **SSH Connection** verweist auf das in Ihrem Image eingerichtete Konto.

---

### Wie passe ich die VM beim Start an?

Aktivieren Sie im Schritt **Network** des Assistenten **Cloud-Init script (User Data)** und geben Sie Ihre Konfiguration ein:

```yaml title="user-data.yaml"
#cloud-config
packages:
  - nginx
  - htop
runcmd:
  - systemctl enable --now nginx
```

Siehe [cloud-init konfigurieren](./how-to/configure-cloud-init.md).

---

### Was passiert mit den Disks, wenn ich eine VM lösche?

Sie werden getrennt, nicht gelöscht. Sie bleiben im Menü **Disks**, können an eine andere VM angebunden werden (Option **Existing**) und zählen bis zu ihrer Löschung weiter zum Speicher-Quota des Projekts.

---

### Wie wechsle ich die System-Disk einer VM?

Nicht über **Edit**: Die System-Disk einer bestehenden VM hat keine Aktion („The system disk of an existing VM cannot be replaced: the VM boots from it.“). Löschen Sie die VM; ihre Disks werden getrennt und bleiben erhalten. Erstellen Sie sie anschließend mit dem Assistenten neu: Wählen Sie im Schritt **Storage** bei der **System Disk (Boot)** **Existing** und die gewünschte Disk (eine nicht angebundene System-Disk), und binden Sie die Daten-Disks auf dieselbe Weise wieder an. Siehe [Eine Disk an eine VM anbinden](../storage/disks/how-to/attach-to-vm.md).

---

### Kann ich auf die serielle Konsole oder VNC der VM zugreifen?

Ja, über den Reiter **Console** auf der Seite einer laufenden VM: **Screen (VNC)** für den grafischen Bildschirm, **Serial console** für die serielle Schnittstelle. Erforderlich sind mindestens die Rolle **Use** im Projekt und, für die Anmeldung an der seriellen Schnittstelle, ein Konto mit Passwort in der VM. Siehe [Die Konsole einer VM öffnen](./how-to/use-console.md). Für die tägliche Arbeit erfolgt der Zugriff per SSH (Linux) oder RDP (Windows).

---

### Warum ist die Schaltfläche Edit in der Liste ausgegraut?

Im Menü **Actions** der Liste ist **Edit** nur verfügbar, wenn die VM **Running** ist. Um eine gestoppte VM zu ändern, öffnen Sie ihre Detailseite und klicken Sie auf **Edit**.
