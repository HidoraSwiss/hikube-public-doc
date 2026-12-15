---
title: Hikube Console v1.6.0
authors: [hikube]
tags: [release]
---

Cette version permet de copier un disque depuis la console, affiche la consommation du mois calculée par la plateforme et montre les adresses publiques des clusters Kubernetes.

<!-- truncate -->

## Ajouté

- **Disques** — L'assistant de création propose une nouvelle source, **Copie d'un disque**, qui crée un disque avec le contenu d'un disque du projet, sans toucher à ce dernier. La taille est préremplie avec celle de la source, qui en est le minimum ; le chiffrement est imposé quand la source est chiffrée. Un disque monté par une instance démarrée, ou déjà en cours de copie, reste visible dans la liste, grisé, avec la raison. L'action **Copier** de la liste des disques, et **Copier le disque** sur la page d'un disque, ouvrent l'assistant sur ce disque. Une copie affiche **Copie de** suivi du nom de sa source.

- **Instances VM** — Une VM dont un disque est en cours de copie ne peut pas démarrer : la console l'explique, en nommant le disque et sa copie, et invite à réessayer une fois la copie terminée.

- **Kubernetes** — La page d'un cluster affiche ses **IP publiques** : l'adresse de chaque Service LoadBalancer, avec ses ports, copiable en un clic.

## Modifié

- **Tableau de bord** — La consommation du mois est désormais calculée par la plateforme, au prix du catalogue, au lieu d'être estimée par la console. Chaque disque n'est compté qu'une fois, et les montants suivent le format de votre langue.

- **Création de ressources** — Les prix affichés dans les assistants de création suivent le format de votre langue. L'estimation du coût d'un disque n'inclut plus la licence Windows, facturée avec l'instance.

- **En-tête** — Un lien **Documentation** ouvre cette documentation dans la langue de la console, à côté du lien vers le support. Le thème, la langue et la devise de facturation se règlent désormais depuis le menu du compte. Le bouton d'envoi de commentaires est retiré : le support reste joignable depuis l'en-tête.

- **Organisation et projets** — Les membres d'une organisation et d'un projet sont triés par adresse e-mail.
