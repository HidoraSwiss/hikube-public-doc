---
title: Console Hikube v1.5.2
authors: [hikube]
tags: [release]
---

La console accompagne l'API v1.7.2. La taille d'un cluster MariaDB, MongoDB ou RabbitMQ se change depuis sa page de modification, changer de projet garde la section ouverte, et l'accessibilité progresse encore.

<!-- truncate -->

## Ajouté

- **MariaDB, MongoDB, RabbitMQ** — La taille d'un cluster se change depuis sa page de modification, comme pour PostgreSQL et Redis. Le cluster redémarre pour prendre sa nouvelle taille.

## Modifié

Ces changements modifient un comportement existant de la console.

- **Navigation** — Changer de projet garde la section ouverte : depuis la liste des instances VM, on arrive sur la liste des instances VM du nouveau projet. Depuis la fiche d'une ressource ou un formulaire, on arrive sur la liste de sa section.

- **Accessibilité** — Les titres de chaque page suivent une hiérarchie cohérente. Les cartes de choix, comme les gabarits d'instance, reposent sur des boutons radio et des cases à cocher natifs. L'élément qui a le focus dans un menu ou une liste déroulante porte un contour contrasté. Un gabarit refusé dans un assistant est annoncé et reçoit le focus.

- **Sauvegardes** — Sur un écran étroit, les tableaux Activité, Protection, Archives et Restaurations passent en disposition empilée, en gardant leurs tris et la sélection.

- **Thème** — Le vert de la console reprend exactement celui de la marque.

- **Performance** — Chaque section ne charge que ses propres textes, ce qui allège les pages.

## Corrigé

- **Sauvegardes** — Le nom d'un plan est vérifié pendant la saisie, avec un message qui dit ce qui est accepté. Un plan mensuel se programme par une expression cron, dont l'onglet donne un exemple.

- **Instances VM** — L'indication « Redémarrage requis » ne s'affiche plus sur une instance arrêtée : elle prendra le changement à son prochain démarrage.

- **Thème** — Le thème sombre est conservé quand la langue change.
