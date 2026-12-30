---
title: Serverless SQL Database
subgroup: Bases de données
statut: GA
gcp: aucun
docs:
  Page produit: https://www.scaleway.com/en/serverless-sql-database/
  Documentation: https://www.scaleway.com/en/docs/serverless-sql-databases/
  Vue d'ensemble et limites: https://www.scaleway.com/en/docs/serverless-sql-databases/reference-content/serverless-sql-databases-overview/
  Différences avec PostgreSQL: https://www.scaleway.com/en/docs/serverless-sql-databases/reference-content/known-differences/
  Extensions: https://www.scaleway.com/en/docs/serverless-sql-databases/reference-content/supported-postgresql-extensions/
  API: https://www.scaleway.com/en/developers/api/serverless-databases
---

## Ce que c'est

**PostgreSQL sans instance à dimensionner** : le calcul s'ajuste à la charge et peut descendre à zéro, le stockage croît seul. Un *pooler* de connexions est intégré.

- **Calcul** : de 0 à **15 vCPU** et 60 Go de RAM (4 Go par vCPU), entre un minimum et un maximum choisis.
- **Ajustement** : +25 % après 10 secondes au-dessus de 90 % du processeur, -25 % après 10 secondes sous 70 %, au plus une opération par minute.
- **Mise en veille** après **5 minutes** sans requête, même si des clients restent connectés. Le réveil prend en général moins de 5 secondes. Un minimum de 1 vCPU évite le démarrage à froid.
- **Limites** : stockage **1 To**, **1 000 connexions** au maximum (en proportion du calcul alloué), requête SQL de 1 024 Ko au plus.
- **Authentification par IAM** : l'identifiant est celui d'un principal [IAM](#iam), le mot de passe une clé secrète. Pas d'utilisateurs ni de `GRANT` gérés en SQL.
- **Sauvegardes** logiques quotidiennes, 7 jours inclus. Restaurer ou exporter consomme du calcul facturé.
- **Versions** : PostgreSQL 17 et 18 parmi les versions proposées.
- **Régions** : Paris (la documentation d'API cite aussi Amsterdam et Varsovie, le catalogue ne tarife que `fr-par`).

### Incompatibilités

La mutualisation des sessions retire des fonctions de PostgreSQL :

- pas de tables ni de vues temporaires, pas de `REFRESH MATERIALIZED VIEW CONCURRENTLY` ;
- pas de `CREATE SUBSCRIPTION` ni de transactions préparées ; `LISTEN`/`NOTIFY` et `pg_advisory_lock` sans garantie (donc pas de verrou d'état Terraform fiable avec le backend `pg`) ;
- `SET` et `search_path` partagés entre clients : les placer dans une transaction ;
- les outils d'ingestion qui exigent des tables temporaires (Airbyte, Fivetran, Meltano) ne peuvent pas **écrire** dans la base.

### Facturation

Calcul à la seconde : **0,0000382 € par vCPU-seconde**, soit environ 0,14 € par vCPU et par heure active, RAM comprise. Stockage : 0,000272 € par Go et par heure (environ 0,20 € par mois), dû même en veille.

## À quoi ça sert

- Applications à trafic intermittent : outils internes, environnements de test, prototypes, API couplées à [Serverless Containers](#serverless-containers) ou [Functions](#serverless-functions).
- Une base par client ou par branche, sans coût de calcul au repos.

**À éviter** pour une charge continue, moins chère et plus complète sur [Managed Database](#postgresql-mysql) ; dès qu'on a besoin de rôles SQL, de réplication logique entrante ou de tables temporaires.

> [!TIP]
> Garder les transactions à quelques secondes : l'ajustement de capacité se fait entre deux transactions.

## Piloter

- **CLI** : `scw sdb-sql database` (`create`, `list`, `update`, `restore`), `scw sdb-sql backup` (`list`, `export`).
- **Terraform** : `scaleway_sdb_sql_database`, avec les applications et politiques IAM.
- **API** : `/serverless-sqldb/v1alpha1/regions/{region}/databases` (version alpha de l'API, produit disponible).

```bash
psql "postgres://PRINCIPAL_ID:SECRET_KEY@HOST:5432/DATABASE?sslmode=require"
```

## Venant de GCP

- Aucun équivalent direct : Cloud SQL ne descend pas à zéro, Firestore n'est pas relationnel. L'analogue le plus proche dans d'autres clouds est Aurora Serverless v2.
- L'accès se pilote par IAM de bout en bout, comme avec l'authentification IAM de Cloud SQL, mais sans proxy.

## Alternatives en logiciel libre

- **Neon** : PostgreSQL à calcul et stockage séparés, mise à zéro et branches (licence Apache 2.0).
- **CloudNativePG** : hibernation déclarative de clusters PostgreSQL sur Kubernetes.
- **PgBouncer** : le pooler de connexions, à placer devant un PostgreSQL classique.
