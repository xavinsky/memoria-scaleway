---
title: Data Warehouse for ClickHouse
subgroup: Analytique
statut: GA
gcp: BigQuery
docs:
  Page produit: https://www.scaleway.com/en/data-warehouse-for-clickhouser/
  Documentation: https://www.scaleway.com/en/docs/data-warehouse/
  Concepts: https://www.scaleway.com/en/docs/data-warehouse/concepts/
  Fonctions et limites: https://www.scaleway.com/en/docs/data-warehouse/reference-content/features-limitations/
  API: https://www.scaleway.com/en/developers/api/data-warehouse
---

## Ce que c'est

**ClickHouse** managé : base analytique en colonnes, interrogée en SQL. L'unité est le *deployment*, un cluster dimensionné en vCPU.

- **Shards et réplicas.** Les données sont réparties sur des *shards*, chacun copié sur plusieurs nœuds. Le **nombre de shards est fixé à la création** ; le nombre de réplicas reste modifiable.
- **Autoscaling** du calcul entre un minimum et un maximum de vCPU, jusqu'à **30 vCPU et 120 Go de RAM**.
- **Arrêt et redémarrage** : un déploiement arrêté ne facture plus de calcul, seulement le stockage.
- **Stockage séparé** du calcul, déporté sur du stockage objet avec cache local (*bottomless storage*).
- **Load Balancer** inclus même à un nœud : on ne choisit pas le nœud qui répond.
- **Réplication automatique** : `CREATE DATABASE` s'exécute sur tout le cluster et les moteurs `MergeTree` sont créés en variante `Replicated*`.
- **Objets** : tables, vues matérialisées, dictionnaires, *named collections*.
- **Réseau** : points d'accès publics supprimables, Private Network, routage VPC (donc VPC Peering et VPN).
- **Régions** : Paris et Milan au catalogue. SLA publié. Métriques et journaux dans Cockpit.

### Facturation

Calcul au **milli-vCPU** consommé : 0,000124 € par mvCPU et par heure, soit environ 0,124 € par vCPU et par heure. Stockage : 0,0000273 € par Go et par heure (environ 0,02 € par mois). Prix hors taxes.

## À quoi ça sert

- Analytique en temps réel à faible latence : tableaux de bord, métriques produit, événements, journaux.
- Entrepôt de taille petite à moyenne alimenté depuis Object Storage, Kafka ou des bases opérationnelles.
- Restitution avec les outils de BI (Power BI, Toucan, Grafana, Metabase).

**À éviter** pour les transactions et les mises à jour ligne à ligne ([PostgreSQL](#postgresql-mysql)) ; pour des traitements Python ou Spark lourds, voir [Clusters for Apache Spark](#spark).

> [!WARNING]
> Choisir le nombre de shards et la clé de *sharding* avant de charger : changer le premier impose un nouveau déploiement.

## Piloter

- **CLI** : `scw datawarehouse` (`deployment`, `database`, `user`, `endpoint`, `preset list`, `version list`).
- **Terraform** : `scaleway_datawarehouse_deployment`, `..._database`, `..._user`.
- **API** : `/datawarehouse/v1beta1/regions/{region}/deployments`, avec `start` et `stop`.
- **SQL** : console HTTP ClickHouse intégrée à la console, `clickhouse-client`, pilotes HTTP.

```python
import clickhouse_connect

client = clickhouse_connect.get_client(host="HOST", port=8443, username="USER", password="PASSWORD", secure=True)
print(client.query("SELECT version()").result_rows)
```

## Venant de GCP

- L'équivalent d'usage est **BigQuery**, mais le modèle diffère : on dimensionne un cluster (vCPU, shards, réplicas) au lieu de payer à la requête ou au *slot*.
- La modélisation compte davantage : clé de tri (`ORDER BY`), partitionnement et clé de sharding pèsent sur les performances.
- Pas d'équivalent de BigQuery ML, ni du partage de datasets par IAM : les droits sont ceux de ClickHouse.

## Alternatives en logiciel libre

- **ClickHouse** : le moteur, sous Apache 2.0, déployable avec un opérateur Kubernetes.
- **Apache Doris**, **StarRocks** : entrepôts analytiques temps réel.
- **DuckDB** : analytique embarquée, suffisante pour des fichiers Parquet de taille modérée.
- **Trino** : SQL fédéré sur Object Storage et bases existantes.
