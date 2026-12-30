---
title: Ingestion batch et ELT
docs:
  Cron schedules reference: https://www.scaleway.com/en/docs/serverless-jobs/execution-and-scheduling/cron-schedules/
  Jobs limitations: https://www.scaleway.com/en/docs/serverless-jobs/concepts/jobs-limitations/
  Data Orchestrator DSL reference (based on Open Workflow Specification): https://www.scaleway.com/en/docs/data-orchestrator/reference-content/dsl-reference/
  How to import data into a Data Warehouse for ClickHouse® deployment: https://www.scaleway.com/en/docs/data-warehouse/how-to/import-data/
  Clusters for Apache Spark™ - Concepts: https://www.scaleway.com/en/docs/apache-spark/concepts/
  CLI scw jobs: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/jobs.md
---

Un pipeline par lots se conçoit d'abord sur une question : **où a lieu la transformation ?** Après le chargement, en
SQL dans l'entrepôt (*ELT*), ou avant, dans un traitement (*ETL*). Chez Scaleway il n'y a ni service de transfert ni
moteur de pipeline : le traitement est un conteneur dans [Serverless Jobs](#serverless-jobs) ou un cluster
[Spark](#spark).

```
sources ──> Job « extraire » ──> Object Storage raw/ ──> entrepôt (table brute) ──SQL──> marts
   ▲                                    ▲
 API, base, SFTP              conservé, jamais modifié           planification : CRON ou Data Orchestrator
```

## Choisir le moteur

| Volume par exécution | Moteur | Où |
|---|---|---|
| Jusqu'à quelques Go | Python, **DuckDB**, **Polars** | un job (6 vCPU, 16 Go, 10 Go de disque au plus) |
| Au-delà, mais une machine suffit | les mêmes | une [Instance](#instances) créée et supprimée par le pipeline |
| Distribué | **Spark** | [Spark](#spark), workers ramenés à zéro entre deux runs |
| Déjà dans l'entrepôt | SQL, **dbt** | [ClickHouse](#data-warehouse) |

## ETL ou ELT

| | ELT | ETL |
|---|---|---|
| Rejouer une transformation | relancer le SQL | relire les fichiers |
| Données sensibles | arrivent brutes : à protéger | filtrées avant d'atterrir |
| Logique | SQL | tout code |
| Coût | calcul de l'entrepôt | calcul du job en plus |

**ELT par défaut.** ETL quand il faut masquer des données, lire des formats que l'entrepôt ne lit pas, ou appeler une
API ligne par ligne.

## Extraire avec un job

```bash
scw jobs definition create name=extraire-commandes \
  image-uri=rg.fr-par.scw.cloud/$NS/extract:1.4 \
  cpu-limit=2000 memory-limit=4096 job-timeout=3600 \
  cron-schedule.schedule="0 2 * * *" cron-schedule.timezone=Europe/Paris \
  retry-policy.max-retries=2
```

```python
# extract.py : une date logique en paramètre, un seul fichier par partition
import os, duckdb

jour = os.environ["JOUR"]                      # AAAA-MM-JJ
db = duckdb.connect()
db.execute("INSTALL httpfs; LOAD httpfs; INSTALL postgres; LOAD postgres")
db.execute(f"""CREATE SECRET (TYPE s3, KEY_ID '{os.environ["SCW_ACCESS_KEY"]}',
    SECRET '{os.environ["SCW_SECRET_KEY"]}', ENDPOINT 's3.fr-par.scw.cloud', REGION 'fr-par')""")
db.execute(f"ATTACH '{os.environ['PG_DSN']}' AS src (TYPE postgres, READ_ONLY)")
db.execute(f"""COPY (SELECT * FROM src.public.commandes WHERE cree_le::date = DATE '{jour}')
    TO 's3://boutique-data/raw/commandes/date={jour}/data.parquet' (FORMAT parquet)""")
```

Sans variable `JOUR`, le programme prend la veille : le CRON ne passe pas de date, un *backfill* si.

## Charger et transformer

```sql
-- Remplace la partition du mois, rejouable sans doublon
CREATE TABLE IF NOT EXISTS raw.commandes
(id UInt64, client_id UInt64, cree_le DateTime, montant Decimal(12,2))
ENGINE = MergeTree PARTITION BY toYYYYMM(cree_le) ORDER BY (client_id, cree_le);

ALTER TABLE raw.commandes DELETE WHERE toDate(cree_le) = '2026-12-23';

INSERT INTO raw.commandes
SELECT id, client_id, cree_le, montant
FROM s3('https://s3.fr-par.scw.cloud/boutique-data/raw/commandes/date=2026-12-23/*.parquet',
        'ACCESS_KEY', 'SECRET_KEY', 'Parquet');
```

`ALTER TABLE ... DELETE` est asynchrone et coûteux : pour des remplacements quotidiens, préférer une partition par jour
(volumes élevés) avec `ALTER TABLE ... DROP PARTITION`, ou un `ReplacingMergeTree` sur la clé.

Les transformations suivantes sont des modèles **dbt** (adaptateur `dbt-clickhouse`) versionnés, lancés par un job.

## Enchaîner

| Besoin | Outil |
|---|---|
| Une étape | CRON du job |
| Quelques étapes en série ou parallèle | [Data Orchestrator](#data-orchestrator) |
| Dépendances riches, reprise d'historique, capteurs | Airflow ou Dagster sur [Kapsule](#kapsule) |

Voir [Orchestration](#orchestration).

## Idempotence et backfills

- Chaque exécution porte une **date logique** et écrit toujours au même endroit.
- Écraser la partition plutôt qu'ajouter.
- Un *backfill* lance le même job avec `environment-variables.JOUR=...`, par plages, sous le quota d'exécutions
  parallèles (10 à 50 par défaut).
- Garder `raw/` avec un [cycle de vie](#object-storage-cycle-de-vie) : tout peut être recalculé.

## Pièges

- **Mémoire** : `/tmp` est en mémoire dans un job ; écrire les gros fichiers temporaires ailleurs.
- **Architecture** : images `linux/amd64` seulement, à préciser depuis un Mac.
- **Petits fichiers** : un fichier par lot, pas un par ligne.
- **Fuseaux** : fixer celui du CRON et dire dans quel fuseau est la date logique.
- **Serverless SQL** n'accepte pas d'outils d'ingestion à tables temporaires (Airbyte, Fivetran, Meltano).

## Alternatives en logiciel libre

- **dbt Core** (Apache 2.0) et **SQLMesh** (Apache 2.0) : transformations SQL versionnées.
- **dlt** (Apache 2.0) et **Meltano** (MIT) : connecteurs d'extraction.
- **Apache Spark** (Apache 2.0) : traitements distribués.
- **Apache Hop** (Apache 2.0) : conception graphique.
