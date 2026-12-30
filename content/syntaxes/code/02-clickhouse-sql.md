---
title: SQL ClickHouse, l'essentiel
docs:
  How to import data into a Data Warehouse for ClickHouse® deployment: https://www.scaleway.com/en/docs/data-warehouse/how-to/import-data/
  How to understand sharding and replication in Data Warehouse for ClickHouse®: https://www.scaleway.com/en/docs/data-warehouse/how-to/understand-sharding-replication/
---

```sql
-- agréger
SELECT toStartOfMonth(jour) AS mois, magasin_id, sum(montant) AS total
FROM ventes
GROUP BY mois, magasin_id
ORDER BY mois, total DESC;

-- conditions dans l'agrégat
SELECT countIf(montant > 100) AS grosses, uniq(produit_id) AS produits FROM ventes;

-- dernière valeur par clé
SELECT magasin_id, argMax(montant, jour) AS dernier FROM ventes GROUP BY magasin_id;

-- les 3 premiers par groupe
SELECT magasin_id, produit_id, montant FROM ventes
ORDER BY magasin_id, montant DESC
LIMIT 3 BY magasin_id;

-- vue matérialisée alimentée à l'insertion
CREATE MATERIALIZED VIEW ventes_jour
ENGINE = SummingMergeTree ORDER BY (jour, magasin_id)
AS SELECT jour, magasin_id, sum(montant) AS total FROM ventes GROUP BY jour, magasin_id;
```

Modélisation : [Modéliser dans ClickHouse](#entrepot-clickhouse).
