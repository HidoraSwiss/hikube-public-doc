---
sidebar_position: 6
title: "FAQ — Disques"
sidebar_label: FAQ
description: "Réponses aux questions sur les disques Hikube : différence avec un bucket S3, attachement aux VM, réduction de taille, choix de la réplication, suppression."
---

# FAQ — Disques

### Quelle différence entre un disque et un bucket S3 ?

Un **disque** est un volume bloc attaché à une seule VM, que le système d'exploitation formate et monte comme un disque local. Un [bucket S3](../buckets/overview.md) est un stockage objet accessible par API HTTPS depuis n'importe quelle application, sans être attaché à une machine.

---

### Puis-je créer un disque directement depuis l'assistant de VM ?

Oui. À l'étape **Stockage** de l'assistant de création de VM, chaque volume en mode **Nouveau** crée un disque. Ces disques apparaissent ensuite dans **Infrastructure** → **Disques**, comme ceux créés depuis le menu **Disques**.

---

### Un disque peut-il être attaché à plusieurs VM ?

Non. Un disque est attaché à une seule VM à la fois. Pour le déplacer, détachez-le de la première VM, puis attachez-le à la seconde (voir [Attacher un disque à une VM](./how-to/attach-to-vm.md)).

---

### Que deviennent les disques quand je supprime une VM ?

Ils sont **détachés** et conservés, avec leurs données. Ils restent dans la liste **Disques de Stockage** au statut **Prêt** et continuent de consommer le quota de stockage du projet jusqu'à leur suppression.

---

### Peut-on réduire la taille d'un disque ?

Non. « La réduction de taille n'est pas supportée » : un disque ne peut qu'être agrandi. Pour réduire l'espace utilisé, créez un disque plus petit, copiez-y les données depuis la VM, puis supprimez l'ancien. Via l'API, une réduction est refusée avec le code `30200`, y compris lorsqu'elle passe par la mise à jour d'une VM.

---

### Peut-on activer le chiffrement ou changer la réplication après la création ?

Non. Le chiffrement et le type de réplication se choisissent à la création ; seule la taille est modifiable ensuite. Pour changer la réplication ou chiffrer un disque en clair, créez une copie du disque avec les options voulues (voir [Copier un disque](./how-to/copy-disk.md)). La copie d'un disque chiffré reste chiffrée.

---

### Peut-on copier un disque ?

Oui. La source **Copie d'un disque** crée un nouveau disque avec le contenu d'un disque du même projet. Le disque copié doit être **Prêt** ou attaché à une VM arrêtée, et la copie occupe deux fois sa taille du quota de stockage tant qu'elle n'est pas terminée. Voir [Copier un disque](./how-to/copy-disk.md).

---

### Quelle réplication choisir ?

- **Réplication Asynchrone** (recommandée) : convient à la plupart des charges de travail. RPO < 5 min.
- **Réplication Synchrone** : pour les données dont la perte doit être minimale. RPO < 1 min.

Dans les deux cas, le RTO est inférieur à 5 minutes.

---

### Quelle est la taille minimale d'un disque système ?

Elle dépend de l'image : 40 Go pour Oracle Linux, 28 Go pour Windows Server, 20 Go pour les autres images. La console applique automatiquement ce minimum lorsque vous sélectionnez l'image (« Cette image demande un disque d'au moins … Go »).

---

### Comment est facturé un disque ?

L'assistant affiche un **Coût estimé** : un tarif par Go et par mois, et le coût mensuel correspondant à la taille choisie. Le tarif dépend du chiffrement. La licence Windows n'y est pas comprise : elle est facturée par vCPU de la VM qui démarre sur le disque.

---

### Pourquoi ne puis-je pas supprimer mon disque ?

La console refuse la suppression d'un disque qu'une VM utilise encore :

- disque attaché à une VM : « Le disque ne peut pas être supprimé car il est en cours d'utilisation. » depuis la page du disque, ou un message équivalent depuis la liste **Disques de Stockage**. Détachez-le d'abord depuis la page de modification de la VM ;
- disque détaché que la VM utilise encore : « Ce disque a été détaché, mais sa VM l'utilise encore jusqu'à son prochain redémarrage. Redémarrez la VM, puis réessayez. » Un disque détaché reste utilisé par la VM jusqu'à son prochain redémarrage.

Redémarrez la VM, puis attendez quelques minutes avant de supprimer le disque : une suppression trop rapide peut laisser l'espace occupé dans votre quota. Via l'API, ces refus portent les codes `30007` (disque attaché) et `30201` (disque détaché, encore utilisé jusqu'au redémarrage de la VM).
