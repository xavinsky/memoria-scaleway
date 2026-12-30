---
title: Object Storage, organisation et cycle de vie
docs:
  Lifecycle rules reference: https://www.scaleway.com/en/docs/object-storage/storage-classes/lifecycle-rules-reference/
  Understanding storage classes: https://www.scaleway.com/en/docs/object-storage/storage-classes/understanding-storage-classes/
  Use bucket versioning: https://www.scaleway.com/en/docs/object-storage/data-protection/versioning/
  How to use object lock: https://www.scaleway.com/en/docs/object-storage/data-protection/object-lock/
---

[Object Storage](#object-storage) porte les données brutes, les fichiers d'analyse, les exports et les sauvegardes. Trois
décisions : comment ranger, dans quelle classe, combien de temps.

## Organiser

```
s3://boutique-data/
  raw/source=crm/date=2026-12-24/…     reçu tel quel, jamais modifié
  staging/clients/date=2026-12-24/…    nettoyé, Parquet
  marts/ventes/mois=2026-12/…          prêt à consommer
```

- Un bucket par environnement et par niveau de sensibilité : les droits se posent d'abord au bucket.
- Partitions `clé=valeur` dans le chemin : DuckDB, Spark et ClickHouse ne lisent que ce qu'il faut.
- **Parquet** à partir de `staging`, fichiers de 100 Mo à 1 Go.

## Choisir la classe

| Classe | Pour 1 To par mois | Durée minimale avant transition | Usage |
|---|---|---|---|
| Multi-AZ | environ 16 € | | données actives et précieuses |
| One Zone - IA | environ 8 € | 30 jours | recalculable, peu lu |
| Glacier | environ 2,50 € | 90 jours | archives |

La restauration depuis Glacier est facturée (0,009 € par Go) et **n'est pas immédiate** : de quelques minutes à 24 heures
pour démarrer.

## Règles de cycle de vie

```json
{
  "Rules": [
    {
      "ID": "raw", "Status": "Enabled", "Filter": {"Prefix": "raw/"},
      "Transitions": [
        {"Days": 30, "StorageClass": "ONEZONE_IA"},
        {"Days": 180, "StorageClass": "GLACIER"}
      ]
    },
    {
      "ID": "temporaires", "Status": "Enabled", "Filter": {"Prefix": "tmp/"},
      "Expiration": {"Days": 7},
      "AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 2}
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket boutique-data \
  --lifecycle-configuration file://cycle.json --endpoint-url https://s3.fr-par.scw.cloud
```

Les règles sont évaluées une fois par jour. Avant de mettre `raw/` en One Zone, se demander s'il peut être **recollecté** :
sinon il reste en Multi-AZ.

## Protéger

| Risque | Parade |
|---|---|
| Écrasement ou suppression | **versioning**, avec expiration des anciennes versions |
| Rançongiciel, erreur d'administrateur | **Object Lock** (irréversible une fois activé) |
| Perte de la région | copie planifiée vers une autre région (**rclone** dans un job) |
| Accès trop large | une application [IAM](#iam) par usage, politique de bucket |

> [!WARNING]
> Une politique de bucket remplace la logique d'autorisation : un principal autorisé par IAM mais absent de la politique
> perd l'accès. Y inclure l'administrateur avant de l'appliquer.

## Limites à connaître

Objet de 5 To au plus, 100 buckets par Project par défaut, 1 000 versions par objet. Aucune notification d'événement
vers une file : voir [Orchestration](#orchestration).
