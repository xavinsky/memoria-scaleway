---
title: Cloud Essentials for Apache Superset
subgroup: Analytique
statut: bêta privée
gcp: Looker Studio
docs:
  CLI: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/dataviz.md
---

## Ce que c'est

**Apache Superset** déployé et géré par Scaleway : exploration SQL et tableaux de bord. Le CLI et l'API le nomment
`dataviz`.

- Déploiement à un nombre de nœuds et un type de nœud choisis, volume Block Storage 5K ou 15K.
- Point d'accès public ou Private Network.
- Utilisateurs gérés par l'API ; montée de version par `upgrade`.
- Région : Paris.

> [!PREVERSION]
> Ni page de documentation, ni tarif au catalogue : disponibilité et conditions à confirmer auprès de Scaleway.

## À quoi ça sert

Tableaux de bord sur [Data Warehouse](#data-warehouse) ou [PostgreSQL](#postgresql-mysql) sans exploiter Superset.

## Piloter

- **CLI** : `scw dataviz deployment`, `endpoint`, `user`, `node-type list`, `version list`.

## Venant de GCP

Tient le rôle de **Looker Studio** (tableaux de bord), avec SQL Lab en plus.

## Alternatives en logiciel libre

- **Apache Superset** auto-hébergé (Apache 2.0).
- **Metabase** (AGPL).
