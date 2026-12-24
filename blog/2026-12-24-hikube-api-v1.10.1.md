---
title: Hikube API v1.10.1
authors: [hikube]
tags: [release]
---

Cette version corrective refuse la création d'une base managée quand le quota du projet ne suffit pas, au lieu de la laisser bloquée en cours de création.

<!-- truncate -->

## Modifié

- **Bases managées** — À la création d'un cluster PostgreSQL, MariaDB, Redis, MongoDB ou RabbitMQ, l'API vérifie que le quota de CPU et de mémoire du projet suffit. Sinon, elle répond par une erreur 400 qui indique de combien augmenter le quota, et rien n'est créé. Nouveaux codes : 80207 (PostgreSQL), 110209 (MariaDB), 120209 (Redis), 140208 (RabbitMQ) et 150207 (MongoDB).

## Corrigé

- **MariaDB, MongoDB et RabbitMQ** — La réponse à la modification d'un cluster contient désormais `preset` et `resources`, comme la lecture du cluster. Un changement de taille y est donc visible tout de suite.

- **Bases managées** — La modification d'un cluster en cours de suppression renvoie toujours le code 10010. Elle pouvait renvoyer un autre code, par exemple 80201 pour le passage d'une instance unique à un cluster répliqué.
