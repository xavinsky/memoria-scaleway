---
title: Lakehouse et Iceberg
docs:
  Clusters for Apache Spark™ - Concepts: https://www.scaleway.com/en/docs/apache-spark/concepts/
  How to create an Apache Spark™ cluster: https://www.scaleway.com/en/docs/apache-spark/how-to/create-spark-cluster/
  Supported Object Storage API calls: https://www.scaleway.com/en/docs/object-storage/api-clients/s3-api-support/
---

Un lakehouse garde les tables dans l'[Object Storage](#object-storage) sous un **format ouvert**, que plusieurs moteurs
lisent et écrivent. Scaleway n'a **ni table Iceberg managée ni catalogue** : tout s'assemble.

```
                 ┌── Spark (managé) ── écritures en masse
catalogue ───────┼── Trino (Kapsule) ── SQL interactif
(Kapsule + PG)   └── DuckDB (job) ── petits traitements
        │
   Object Storage : données Parquet + métadonnées Iceberg
```

| Couche | Choix |
|---|---|
| Stockage | [Object Storage](#object-storage), Multi-AZ |
| Format de table | **Apache Iceberg** (ou **Delta Lake**) |
| Catalogue | **Lakekeeper**, **Apache Polaris** ou **Nessie**, base [PostgreSQL](#postgresql-mysql) |
| Calcul | [Spark](#spark), **Trino** sur [Kapsule](#kapsule), DuckDB dans un [job](#serverless-jobs) |
| Entretien | compaction et expiration des instantanés, planifiées |

## Faut-il un lakehouse ?

| Situation | Choix |
|---|---|
| Un seul moteur, quelques centaines de Go | [ClickHouse](#data-warehouse) ou PostgreSQL |
| Fichiers en ajout seul, lus par lots | Parquet partitionné, sans format de table |
| Plusieurs moteurs, mises à jour, évolution de schéma, retour dans le temps | Iceberg |

## Configurer Spark

```python
spark = (SparkSession.builder
    .config("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions")
    .config("spark.sql.catalog.lake", "org.apache.iceberg.spark.SparkCatalog")
    .config("spark.sql.catalog.lake.type", "rest")
    .config("spark.sql.catalog.lake.uri", CATALOGUE_URL)
    .config("spark.hadoop.fs.s3a.endpoint", "https://s3.fr-par.scw.cloud")
    .getOrCreate())

spark.sql("""CREATE TABLE IF NOT EXISTS lake.ventes.commandes
    (id BIGINT, cree_le TIMESTAMP, montant DECIMAL(12,2))
    USING iceberg PARTITIONED BY (days(cree_le))""")
```

Les bibliothèques Iceberg et les identifiants S3 sont à ajouter à la configuration du cluster.

## Entretenir

```sql
CALL lake.system.rewrite_data_files('ventes.commandes');
CALL lake.system.expire_snapshots('ventes.commandes', TIMESTAMP '2026-12-01 00:00:00');
CALL lake.system.remove_orphan_files(table => 'ventes.commandes');
```

Sans entretien, les petits fichiers et les anciens instantanés font monter la facture et ralentissent les lectures.

> [!TIP]
> Ces montages ne sont pas documentés par Scaleway. Avant de s'engager, vérifier sur un jeu d'essai l'écriture
> concurrente depuis deux moteurs avec le catalogue choisi.

## Alternatives en logiciel libre

Tous les composants cités sont sous licence Apache 2.0.
