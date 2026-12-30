---
title: Choisir une base ou un stockage
docs:
  Managed Database for PostgreSQL and MySQL - Concepts: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/concepts/
  Serverless SQL Databases FAQ: https://www.scaleway.com/en/docs/serverless-sql-databases/faq/
  Data Warehouse for ClickHouse® - Concepts: https://www.scaleway.com/en/docs/data-warehouse/concepts/
  Cloud Essentials for OpenSearch FAQ: https://www.scaleway.com/en/docs/opensearch/faq/
  Managed MongoDB® - Concepts: https://www.scaleway.com/en/docs/managed-mongodb-databases/concepts/
  Managed Database for Redis™  - Concepts: https://www.scaleway.com/en/docs/managed-databases-for-redis/concepts/
---

Partir des **accès** : qui lit et écrit, combien, avec quelle fraîcheur et quelle cohérence. Le produit vient ensuite.

| Besoin | Choix | À savoir |
|---|---|---|
| Base transactionnelle | [PostgreSQL et MySQL](#postgresql-mysql) | le choix par défaut |
| Relationnel à usage intermittent | [Serverless SQL](#serverless-sql) | PostgreSQL à la demande, restrictions de session |
| Documents | [MongoDB](#mongodb) | réplicas à 3 nœuds en production |
| Cache, sessions | [Redis](#redis) | pas la source de vérité |
| Recherche plein texte, journaux | [OpenSearch](#opensearch) | nombre de *shards* fixé à la création |
| Vecteurs | PostgreSQL avec `pgvector`, ou OpenSearch | |
| Analytique | [Data Warehouse](#data-warehouse) (ClickHouse) | colonnes, insertions par lots |
| Fichiers, brut, archives | [Object Storage](#object-storage) | le socle |
| Disque d'une machine | [Block Storage](#block-storage) | |
| Fichiers partagés | [File Storage](#file-storage) | pas de base de données dessus |
| Événements à rejouer | [Kafka](#kafka), [NATS](#nats) | pas une base de consultation |

## Questions dans l'ordre

1. **Transactions ou analyse ?** Des agrégations sur des millions de lignes n'ont pas leur place sur la base de
   production : répliquer vers l'entrepôt, ou au moins lire sur un *Read Replica*.
2. **PostgreSQL suffit-il ?** Il couvre relationnel, JSON (`jsonb`), plein texte, géographie (PostGIS), vecteurs
   (`pgvector`) et séries temporelles (TimescaleDB). Une base de moins à exploiter.
3. **Trafic continu ou par à-coups ?** Serverless SQL se met en veille après 5 minutes ; une instance se paie en continu.
4. **Que doit-on survivre ?** Panne d'un nœud, d'une zone, d'une région : voir
   [Régions et résilience](#regions-resilience).

## Coûts comparés

Ordres de grandeur au mois (730 h), prix catalogue hors taxes, stockage non compris :

| Solution | Calcul | Par mois |
|---|---|---|
| PostgreSQL `DB-DEV-S` | permanent | environ 11 € |
| PostgreSQL `DB-POP2-2C-8G` | permanent | environ 105 € |
| Serverless SQL, 1 vCPU actif 2 h par jour | à l'usage | environ 8 € |
| Serverless SQL, 1 vCPU actif en continu | à l'usage | environ 100 € |

Le serverless gagne pour les bases qui dorment, et perd pour les charges continues.

## Signes qu'il faut changer

| Signe | Piste |
|---|---|
| Lectures lourdes qui ralentissent l'application | *Read Replica*, cache, puis entrepôt |
| Tables d'événements qui grossissent sans fin | partitionnement, archivage en Parquet |
| Recherche `LIKE '%…%'` lente | index trigramme, puis OpenSearch |
| Limite de connexions atteinte | pooler (**PgBouncer**) |
| Écritures au-delà d'un nœud | répartir par domaine ; aucun SQL distribué managé |

## Ce qui n'existe pas

Ni équivalent de Bigtable, de Spanner ou de Firestore, ni entrepôt entièrement sans serveur.
