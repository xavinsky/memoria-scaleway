---
title: Data hors catalogue
docs:
  Setting up logical replication as a publisher in PostgreSQL: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/api-cli/logical-replication-as-publisher/
  Setting up logical replication as a subscriber in PostgreSQL: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/api-cli/logical-replication-as-subscriber/
  NATS Limitations: https://www.scaleway.com/en/docs/nats/reference-content/limitations/
  Migrating data from one bucket to another: https://www.scaleway.com/en/docs/object-storage/buckets/migrate-data/
  Migrating to Scaleway Managed Databases for PostgreSQL and MySQL: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/migrating-databases/
  Using the snapshot import/export feature with the API: https://www.scaleway.com/en/docs/instances/api-cli/snapshot-import-export-feature/
  Understanding IAM Policies: https://www.scaleway.com/en/docs/iam/policies-permissions/policy/
  Bucket policies overview: https://www.scaleway.com/en/docs/object-storage/access-control/bucket-policies/
  VPC Peering features and limitations: https://www.scaleway.com/en/docs/vpc-peering/reference-content/features-limitations/
---

Services de données sans produit Scaleway, avec le contournement à partir de l'existant.

| Absent | Équivalent GCP | Contournement |
|---|---|---|
| CDC managé | Datastream | réplication logique PostgreSQL, Debezium |
| Traitement de flux managé | Dataflow | Spark Structured Streaming ou moteur auto-hébergé |
| Entrepôt avec ML intégré et partage par IAM | BigQuery, BigQuery ML | [Data Warehouse](#data-warehouse) ClickHouse |
| Transfert de données managé | Storage Transfer Service | outils libres sur une [Instance](#instances) |
| Catalogue et échange de données | Dataplex, Analytics Hub | [IAM](#iam), politiques de bucket, conventions |

## Capture des changements (CDC)

La [base managée](#postgresql-mysql) fournit la **réplication logique** de PostgreSQL, le reste s'assemble.

```
PostgreSQL managé ──(slot logique)──> Debezium (Kapsule) ──> Kafka ou NATS ──> consommateur ──> ClickHouse
        └────────(publication / abonnement)──> autre PostgreSQL
```

- Base **abonnée** (recevoir, migrer sans coupure) : PostgreSQL 16 et plus. Base **éditrice** (émettre) : PostgreSQL 17.
- MySQL managé : aucune capture de changements documentée.
- Éditrice : `rdb.enable_logical_replication`, `hot_standby_feedback` et `sync_replication_slots` activés, les deux
  derniers pour garder la réplication après une bascule. Slot créé avec le drapeau `failover`.
- Abonnée : la connexion sort par une adresse publique du nœud, qui change à une bascule. Le schéma et les séquences
  ne sont pas répliqués.
- **100 slots** par instance, dont 25 réservés à Scaleway. Un slot **inactif depuis 24 h est supprimé**. Un slot non lu
  retient les journaux, jusqu'à la lecture seule faute de place.
- Le branchement de Debezium sur la base managée reste à valider.
- Sans réplication logique : un [job](#serverless-jobs) périodique sur une colonne de date de modification. Il ne voit
  pas les suppressions.

## Traitement de flux

[Kafka](#kafka), [NATS](#nats) ou [Queues](#queues) transportent les messages. Le calcul tourne dans
[Spark](#spark) (Structured Streaming) ou dans un moteur hébergé sur [Kapsule](#kapsule). Voir
[Streaming](#streaming).

## Migration et transferts

| À déplacer | Outil |
|---|---|
| Objets depuis un autre stockage S3 | **rclone** |
| PostgreSQL, avec une coupure | `pg_dump` et `pg_restore` |
| PostgreSQL, sans coupure | réplication logique, base managée en abonnée |
| MySQL vers PostgreSQL | **pgloader** |
| Volumes et images | export et import de snapshots |

Lancer la copie depuis une Instance proche de la destination, mesurer à blanc, puis vérifier avant de basculer. Les
frais de sortie du fournisseur d'origine sont à chiffrer.

## Partage et catalogue de données

| Partage avec | Moyen |
|---|---|
| Une autre application du Project | application IAM et politique de bucket |
| Une autre équipe | Project distinct, droits donnés au cas par cas |
| Un partenaire, ponctuellement | URL présignée à durée courte |
| Un partenaire, en continu | bucket dédié en lecture seule, ou [VPC Peering](#vpc-peering) pour une base |
| Des analystes | utilisateurs en lecture de la base ou de l'entrepôt, outil de BI |

Sans catalogue : un propriétaire et une description par jeu de données, tenus dans le dépôt qui le produit.

## Alternatives en logiciel libre

- **Debezium** (Apache 2.0), **Sequin** (MIT), **PeerDB** (AGPL) : capture et réplication.
- **rclone**, **pgloader** : transferts.
- **dbt**, **OpenMetadata**, **DataHub** : documentation et catalogue.
