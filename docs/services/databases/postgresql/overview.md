---
sidebar_position: 1
title: "PostgreSQL sur Hikube"
sidebar_label: Vue d'ensemble
description: "Découvrez le service PostgreSQL managé de Hikube : cluster répliqué primaire et standby, failover automatique, versions 15 à 18 et gestion depuis la console."
---

import NavigationFooter from '@site/src/components/NavigationFooter';

# PostgreSQL sur Hikube

Hikube propose un service PostgreSQL managé.
La plateforme prend en charge le déploiement et la gestion d'un cluster PostgreSQL **répliqué et auto-réparant**, que vous créez et administrez depuis la [console Hikube](https://console.hikube.cloud) (menu **DB & Messaging** → **PostgreSQL**).

---

## Architecture et fonctionnement

La plateforme automatise la gestion du cycle de vie de la base de données : création, mise à jour, réplication et reprise après incident.

L'architecture est construite autour d'un **cluster répliqué** :

- Un **nœud primaire** (primary) qui traite les écritures et sert de référence pour la cohérence des données.
- Un ou plusieurs **réplicas** (standby) qui reçoivent en continu les modifications par réplication.
- Un mécanisme d'**auto-failover**, qui promeut automatiquement un réplica en nouveau primaire en cas de panne, sans intervention manuelle.

Cette approche garantit :

- **Résilience** face aux pannes matérielles ou logicielles
- **Scalabilité en lecture** grâce à la répartition des requêtes entre les réplicas
- **Simplicité opérationnelle**, car la plateforme gère la coordination et la maintenance du cluster

```mermaid
graph TD
    subgraph Gland
        P1[PostgreSQL primaire] --> PVC1[(Stockage)]
    end

    subgraph Lucerne
        P2[PostgreSQL standby] --> PVC2[(Stockage)]
    end

    subgraph Genève
        P3[PostgreSQL standby] --> PVC3[(Stockage)]
    end

    P1 -->|Réplication| P2
    P1 -->|Réplication| P3
```

---

## Ce que vous gérez depuis la console

| Fonction | Disponible |
|----------|------------|
| Création d'un cluster (version 15 à 18, preset, taille du disque, 1 à 3 réplicas, accès externe) | Oui |
| Bases de données et extensions PostgreSQL | Oui |
| Utilisateurs, droits par base (admin / lecture seule), rotation du mot de passe | Oui |
| Montée de version, changement de preset, augmentation de la taille du disque, modification de l'accès externe | Oui |
| Redémarrage du cluster | Oui |
| Modification du nombre de réplicas d'un cluster (2 à 8) | Oui |
| Passage d'un standalone à un cluster, ou l'inverse, après création | Non, [contactez le support](mailto:support@hidora.io) |
| Sauvegardes programmées ou à la demande, restauration (y compris à un instant précis) | Oui, onglet **Sauvegardes** (voir [Sauvegardes](../../backups/overview.md)) |

---

## Cas d'usage

- **Applications métiers critiques** nécessitant une base fiable et hautement disponible
- **E-commerce et ERP**, où la continuité de service est indispensable
- **SaaS multi-tenant**, permettant de répartir les charges entre primaire et réplicas
- **Business Intelligence et reporting**, grâce à la lecture optimisée sur les réplicas
- **Applications cloud natives**, déployées sur vos clusters Kubernetes Hikube

<NavigationFooter
  nextSteps={[
    {label: "Concepts", href: "../concepts"},
    {label: "Démarrage rapide", href: "../quick-start"},
  ]}
  seeAlso={[
    {label: "Toutes les bases de données", href: "../../"},
  ]}
/>
