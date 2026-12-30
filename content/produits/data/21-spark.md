---
title: Clusters for Apache Spark
subgroup: Analytique
aka: Data Lab for Apache Spark
statut: GA
gcp: Managed Service for Apache Spark (Dataproc)
docs:
  Page produit: https://www.scaleway.com/en/clusters-for-apache-sparktm/
  Documentation: https://www.scaleway.com/en/docs/apache-spark/
  Concepts: https://www.scaleway.com/en/docs/apache-spark/concepts/
  API: https://www.scaleway.com/en/developers/api/data-lab
---

## Ce que c'est

Cluster **Apache Spark** managé, déployé sur Kubernetes, avec un notebook **JupyterLab** facultatif.

- **Composants** : un nœud principal (le *driver*), des **nœuds de travail** CPU ou GPU, un volume persistant pour le *shuffle*, un notebook sur une instance partagée.
- **GPU** : accélération par **NVIDIA RAPIDS Accelerator for Apache Spark**.
- **Mise à l'échelle** manuelle du nombre de nœuds de travail, **jusqu'à zéro** : la configuration et le notebook restent, sans calcul possible.
- **Réseau** : le cluster vit dans un [VPC](#vpc). Un Private Network permet de soumettre des jobs depuis des outils externes (Airflow, autre notebook).
- **Stockage des données** : [Object Storage](#object-storage) par l'interface S3, et toute source compatible.
- **Observabilité** : métriques et journaux dans Cockpit.
- **Région** : Paris.

### Facturation

Nœud principal, nœuds de travail, volume persistant et notebook. Repères du catalogue, hors taxes, par nœud et par heure : `POP2-HC-2C-4G` 0,078 €, `POP2-2C-8G` 0,099 €, `POP2-4C-16G` 0,192 €, `POP2-HC-8C-16G` 0,298 €. Nœud GPU `L4-1-24G` : 0,014 € à la minute (environ 0,85 € par heure). Volume : 0,000136 € par Go et par heure.

## À quoi ça sert

- Transformations batch sur de gros volumes dans Object Storage.
- Préparation de données et ML distribué en notebook.
- Reprise de jobs PySpark existants.

**À éviter** pour quelques dizaines de Go : un [Serverless Job](#serverless-jobs) avec DuckDB ou Polars coûte et se maintient moins. Pour des requêtes SQL interactives, voir [ClickHouse](#data-warehouse).

> [!TIP]
> Redescendre à zéro nœud de travail entre deux traitements : l'ajustement n'est pas automatique.

## Piloter

- **CLI** : `scw datalab datalab` (`create`, `update`, `delete`), `scw datalab node-type list`, `cluster-version list`.
- **Terraform** : `scaleway_datalab`.
- **API** : Data Lab (version bêta de l'API).

```python
df = spark.read.parquet("s3a://BUCKET/evenements/")
df.groupBy("jour").count().write.mode("overwrite").parquet("s3a://BUCKET/agregats/")
```

## Venant de GCP

- Correspond à un cluster Dataproc, sans le mode *serverless* de Managed Service for Apache Spark.
- Pas d'équivalent de Dataflow : pour du streaming, Spark Structured Streaming ou un moteur auto-hébergé.
- Les données se lisent par `s3a://` au lieu de `gs://`.

## Alternatives en logiciel libre

- **Apache Spark** avec le **Spark Kubernetes Operator** sur [Kapsule](#kapsule).
- **Apache Flink** : traitement de flux.
- **DuckDB**, **Polars** : traitements sur une seule machine.
- **Dask**, **Ray** : calcul distribué en Python.
