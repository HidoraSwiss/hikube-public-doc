---
title: "Come attivare Windows su una VM"
description: "Verificare l'attivazione di Windows su una VM Hikube, attivarlo con la Hikube licence dalla propria immagine o usare una propria licenza."
---

# Come attivare Windows su una VM

Cosa fare dipende dall'immagine e dalla licenza del disco di sistema:

| Disco di sistema | Attivazione |
|------------------|-------------|
| Immagine Windows del catalogo | Automatica, nulla da fare |
| La sua immagine, **Hikube licence** | Presso il servizio di attivazione di Hikube, da configurare una volta |
| La sua immagine, **Your own licence** | Con la sua chiave |

La licenza del disco di sistema decide anche la fatturazione: vedere [Licenza Windows](../concepts.md#licenza-windows).

I comandi di questa pagina si eseguono nella VM, in un prompt dei comandi aperto come amministratore.

## Verificare l'attivazione

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /dlv
```

**Risultato atteso:** la riga **License Status** indica **Licensed**.

Su una nuova VM l'attivazione può richiedere alcune ore: Windows riprova da solo ogni 2 ore. Una volta attivato, rinnova automaticamente l'attivazione finché la VM è in funzione.

## Attivare la propria immagine con la Hikube licence

### Prerequisiti

- Un disco di sistema dichiarato **Hikube licence**
- Un'edizione con contratto multilicenza di Windows Server. Una versione di valutazione non si attiva: la converta prima

### Passaggi

1. Trovi la chiave pubblica della sua edizione nell'[elenco di Microsoft](https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys). Questa chiave non è una licenza: indica a Windows di attivarsi presso un servizio di attivazione.
2. La installi, poi indichi l'indirizzo del servizio di Hikube:

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <chiave-pubblica-della-sua-edizione>
cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.hikube.cloud:1688
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

3. [Verifichi l'attivazione](#verificare-lattivazione).

`kms.hikube.cloud` risponde solo alle VM Hikube con Hikube licence.

## Usare una propria licenza

Il disco di sistema deve essere dichiarato **Your own licence** alla creazione. In questo caso Hikube non fattura la licenza e la VM non ha accesso al servizio di attivazione di Hikube.

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <la-sua-chiave>
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

La VM deve poter raggiungere Internet, o il suo server di attivazione.

:::note Immagini del catalogo
Le immagini Windows del catalogo sono sempre con Hikube licence. Per usare la sua licenza, [crei un disco dalla sua immagine](../../storage/disks/how-to/create-from-image.md).
:::

## Windows non si attiva

| Sintomo | Causa probabile | Soluzione |
|---------|-----------------|-----------|
| Errore `0xC004F074`, o nessuna risposta | La VM non raggiunge il servizio di attivazione | Verifichi che il disco di sistema sia con **Hikube licence** e che l'indirizzo sia `kms.hikube.cloud:1688` |
| Lo stesso errore su una VM collegata a un VPC | La rotta predefinita di Windows passa dal VPC | Faccia passare la rotta predefinita dall'interfaccia della rete predefinita |
| Errore `0xC004F038` | Il servizio di attivazione non può ancora rispondere | [Contatti il supporto](mailto:support@hidora.io) |

## Per approfondire

- [Creare una VM Windows](./install-windows-vm.md)
- [Licenza Windows di un disco](../../storage/disks/concepts.md#licenza-windows)
