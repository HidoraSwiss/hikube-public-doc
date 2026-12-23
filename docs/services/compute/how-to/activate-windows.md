---
title: "Comment activer Windows sur une VM"
description: "Vérifier l'activation de Windows sur une VM Hikube, l'activer avec la Licence Hikube depuis votre propre image, ou utiliser votre propre licence."
---

# Comment activer Windows sur une VM

Ce qu'il faut faire dépend de l'image et de la licence du disque système :

| Disque système | Activation |
|----------------|------------|
| Image Windows du catalogue | Automatique, rien à faire |
| Votre image, **Licence Hikube** | Auprès du service d'activation de Hikube, à configurer une fois |
| Votre image, **Votre propre licence** | Avec votre clé |

La licence du disque système décide aussi de la facturation : voir [Licence Windows](../concepts.md#licence-windows).

Les commandes de cette page se lancent dans la VM, dans une invite de commandes ouverte en tant qu'administrateur.

## Vérifier l'activation

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /dlv
```

**Résultat attendu :** la ligne **License Status** indique **Licensed**.

Sur une nouvelle VM, l'activation peut prendre quelques heures : Windows réessaie seul toutes les 2 heures. Une fois activé, il renouvelle son activation automatiquement tant que la VM fonctionne.

## Activer votre image avec la Licence Hikube

### Prérequis

- Un disque système déclaré **Licence Hikube**
- Une édition en volume de Windows Server. Une version d'évaluation ne s'active pas : convertissez-la d'abord

### Étapes

1. Relevez la clé publique de votre édition dans la [liste de Microsoft](https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys). Cette clé n'est pas une licence : elle indique à Windows de s'activer auprès d'un service d'activation.
2. Installez-la, puis indiquez l'adresse du service de Hikube :

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <clé-publique-de-votre-édition>
cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.hikube.cloud:1688
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

3. [Vérifiez l'activation](#vérifier-lactivation).

`kms.hikube.cloud` ne répond qu'aux VM Hikube sous Licence Hikube.

## Utiliser votre propre licence

Le disque système doit être déclaré **Votre propre licence** à sa création. Hikube ne facture alors pas la licence, et la VM n'a pas accès au service d'activation de Hikube.

```bat
cscript //nologo C:\Windows\System32\slmgr.vbs /ipk <votre-clé>
cscript //nologo C:\Windows\System32\slmgr.vbs /ato
```

La VM doit pouvoir joindre Internet, ou votre propre serveur d'activation.

:::note Images du catalogue
Les images Windows du catalogue sont toujours sous Licence Hikube. Pour utiliser votre licence, [créez un disque à partir de votre image](../../storage/disks/how-to/create-from-image.md).
:::

## Windows ne s'active pas

| Constat | Cause probable | Solution |
|---------|----------------|----------|
| Erreur `0xC004F074`, ou aucune réponse | La VM ne joint pas le service d'activation | Vérifiez que le disque système est sous **Licence Hikube** et que l'adresse est bien `kms.hikube.cloud:1688` |
| La même erreur sur une VM reliée à un VPC | La route par défaut de Windows passe par le VPC | Faites passer la route par défaut par l'interface du réseau par défaut |
| Erreur `0xC004F038` | Le service d'activation ne peut pas encore répondre | [Contactez le support](mailto:support@hidora.io) |

## Pour aller plus loin

- [Créer une VM Windows](./install-windows-vm.md)
- [Licence Windows d'un disque](../../storage/disks/concepts.md#licence-windows)
