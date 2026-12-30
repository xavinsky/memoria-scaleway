---
title: Object Storage en code (S3)
docs:
  Understanding Object Storage object operations: https://www.scaleway.com/en/docs/object-storage/api-clients/object-operations/
  Manage multipart uploads: https://www.scaleway.com/en/docs/object-storage/objects/multipart-uploads/
  Using conditional writes: https://www.scaleway.com/en/docs/object-storage/objects/conditional-writes/
---

[Object Storage](#object-storage) parle le protocole **S3** : les outils S3 fonctionnent en changeant le point
d'entrée et la région.

| Région | Point d'entrée |
|---|---|
| Paris | `https://s3.fr-par.scw.cloud` |
| Amsterdam | `https://s3.nl-ams.scw.cloud` |
| Varsovie | `https://s3.pl-waw.scw.cloud` |
| Milan | `https://s3.it-mil.scw.cloud` |

```python
import boto3

s3 = boto3.client(
    "s3",
    endpoint_url="https://s3.fr-par.scw.cloud",
    region_name="fr-par",
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY,
)

s3.upload_file("ventes.parquet", "mon-bucket", "raw/ventes.parquet")

url = s3.generate_presigned_url(
    "get_object", Params={"Bucket": "mon-bucket", "Key": "raw/ventes.parquet"}, ExpiresIn=3600
)
```

```bash
aws s3 ls s3://mon-bucket/ --endpoint-url https://s3.fr-par.scw.cloud --region fr-par
```

La même configuration sert à **DuckDB**, **Spark** (S3A), **Polars** ou **rclone**. Toutes les opérations d'AWS S3 ne
sont pas prises en charge : vérifier dans la documentation du produit.

## Gros fichiers et erreurs

`upload_file` découpe seul en plusieurs parties. Au-delà de 1 000 parties l'envoi échoue : augmenter leur taille.

```python
from boto3.s3.transfer import TransferConfig
from botocore.config import Config

reglages = TransferConfig(multipart_chunksize=100 * 1024 * 1024, max_concurrency=8)
s3 = boto3.client("s3", endpoint_url="https://s3.fr-par.scw.cloud", region_name="fr-par",
                  config=Config(retries={"max_attempts": 8, "mode": "adaptive"}))
s3.upload_file("dump.tar", "mon-bucket", "sauvegardes/dump.tar", Config=reglages)
```

Le mode `adaptive` ralentit quand le service répond qu'il reçoit trop de requêtes.

## Écrire sans écraser

```bash
aws s3api put-object --bucket mon-bucket --key verrou --body verrou.json --if-none-match "*" \
  --endpoint-url https://s3.fr-par.scw.cloud
```

La requête échoue si l'objet existe déjà.
