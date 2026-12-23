---
title: Hikube Console v1.7.1
authors: [hikube]
tags: [release]
---

La console affiche la licence Windows de chaque VM et prévient quand un changement de disque système modifie sa facturation.

<!-- truncate -->

## Ajouté

- **Instances VM** — La page d'une VM Windows affiche sa licence : **Licence Hikube**, **Votre propre licence** ou **Non facturée**. Voir [Licence Windows](/services/compute/concepts/#licence-windows).

- **Instances VM** — Avant de remplacer le disque système d'une VM, le récapitulatif indique si la licence Windows commence ou cesse d'être facturée au prochain démarrage.

## Modifié

- **Instances VM** — Pour une VM créée sur un disque existant, le coût estimé tient compte de la licence Windows de ce disque. Quand la console ne peut pas confirmer cette licence, elle la laisse hors du montant et le précise.

- **Instances VM** — L'assistant ne propose plus de script cloud-init pour une VM créée sur un disque Windows existant.

- **Instances VM** — Quand un type d'instance est trop petit pour une VM, le message d'erreur indique le minimum de vCPU et de mémoire.

## Corrigé

- **Messages d'erreur** — Les bandeaux d'erreur sont de nouveau lisibles dans le thème clair.

- **Clés SSH** — Le message affiché pour une clé SSH invalide indique le format attendu.

- **Disques** — L'URL d'une image personnalisée n'est plus signalée en erreur avant d'avoir été saisie, et le message est traduit.
