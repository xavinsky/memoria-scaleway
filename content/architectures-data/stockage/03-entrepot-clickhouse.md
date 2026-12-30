---
title: Modéliser dans ClickHouse
docs:
  Data Warehouse for ClickHouse® - Concepts: https://www.scaleway.com/en/docs/data-warehouse/concepts/
  How to understand sharding and replication in Data Warehouse for ClickHouse®: https://www.scaleway.com/en/docs/data-warehouse/how-to/understand-sharding-replication/
  Data Warehouse for ClickHouse® features and limitations: https://www.scaleway.com/en/docs/data-warehouse/reference-content/features-limitations/
---

[Data Warehouse](#data-warehouse) est un ClickHouse managé, à calcul dimensionné et stockage sur objet. La performance
vient d'abord de la **modélisation** : ordre de tri, partitions, façon d'insérer.

## Couches

| Base | Contenu |
|---|---|
| `raw` | données telles que reçues |
| `staging` | typées, dédoublonnées |
| `marts` | faits, dimensions, agrégats servis aux outils |

## Choisir le moteur de table

| Moteur | Usage |
|---|---|
| `MergeTree` | faits en ajout seul : le cas courant |
| `ReplacingMergeTree` | dernière version d'une ligne (CDC, dédoublonnage) |
| `SummingMergeTree`, `AggregatingMergeTree` | agrégats tenus à jour |
| `CollapsingMergeTree` | annulation de lignes par signe |

Sur un déploiement répliqué, ces moteurs sont créés en version **Replicated** ; `CREATE DATABASE` s'applique à tout le
cluster.

## La clé de tri

```sql
CREATE TABLE marts.ventes (
    jour Date,
    magasin_id UInt32,
    produit_id UInt32,
    canal LowCardinality(String),
    quantite UInt32,
    montant Decimal(12, 2)
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(jour)
ORDER BY (magasin_id, canal, jour);
```

- `ORDER BY` : les colonnes **les plus filtrées**, de la moins variée à la plus variée. Elle ne se change pas simplement.
- `PARTITION BY` : par mois en général ; des milliers de partitions dégradent tout.
- `LowCardinality(String)` pour les textes à peu de valeurs ; les types les plus étroits ; éviter `Nullable` sans besoin.

## Dimensions et jointures

Dénormaliser les attributs lus souvent dans la table de faits. Pour le reste, des **dictionnaires** chargés en mémoire :

```sql
CREATE DICTIONARY marts.magasins_dict (id UInt32, ville String)
PRIMARY KEY id
SOURCE(CLICKHOUSE(DB 'marts' TABLE 'magasins'))
LIFETIME(3600) LAYOUT(HASHED());

SELECT dictGet('marts.magasins_dict', 'ville', magasin_id) AS ville, sum(montant)
FROM marts.ventes GROUP BY ville;
```

## Agrégats en continu

```sql
CREATE TABLE marts.ventes_jour (jour Date, magasin_id UInt32, total Decimal(18,2))
ENGINE = SummingMergeTree ORDER BY (magasin_id, jour);

CREATE MATERIALIZED VIEW marts.ventes_jour_mv TO marts.ventes_jour AS
SELECT jour, magasin_id, sum(montant) AS total FROM marts.ventes GROUP BY jour, magasin_id;
```

La vue ne traite que les **nouvelles insertions** : remplir l'historique par un `INSERT ... SELECT`. Lire avec
`sum(total)` et `GROUP BY`, car la fusion est différée.

## Insérer

Par lots de milliers de lignes au moins, jamais ligne à ligne. Pour des écritures fréquentes et petites, activer les
insertions asynchrones (`async_insert`).

## Dimensionner

- **Shards** : fixés à la création. **Réplicas** : modifiables.
- Calcul en autoscaling entre un minimum et un maximum de vCPU (jusqu'à 30 vCPU et 120 Go).
- Un déploiement **arrêté** ne paie que le stockage : utile hors des heures de travail.

## Diagnostiquer

```sql
EXPLAIN indexes = 1 SELECT sum(montant) FROM marts.ventes WHERE magasin_id = 12;

SELECT query, read_rows, formatReadableSize(memory_usage), query_duration_ms
FROM system.query_log WHERE type = 'QueryFinish' ORDER BY query_duration_ms DESC LIMIT 10;
```
