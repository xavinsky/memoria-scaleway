---
title: AWS CLI et rclone sur l'Object Storage
docs:
  Configure CLI tools and clients for Object Storage: https://www.scaleway.com/en/docs/object-storage/api-clients/cli-tools-and-clients/
  Understanding Object Storage bucket operations: https://www.scaleway.com/en/docs/object-storage/api-clients/bucket-operations/
  CLI scw object: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/object.md
---

```ini
# ~/.aws/config
[profile scw]
region = fr-par
endpoint_url = https://s3.fr-par.scw.cloud
```

Les clés vont dans `~/.aws/credentials`, sous le même profil. `scw object config install` peut générer la configuration.

```bash
aws s3 mb s3://boutique-data --profile scw
aws s3 cp ventes.parquet s3://boutique-data/raw/ --profile scw
aws s3 sync ./export s3://boutique-data/export --profile scw
aws s3 ls s3://boutique-data/raw/ --recursive --human-readable --summarize --profile scw
aws s3 presign s3://boutique-data/raw/ventes.parquet --expires-in 3600 --profile scw
aws s3api put-bucket-versioning --bucket boutique-data \
  --versioning-configuration Status=Enabled --profile scw
```

## rclone

```ini
[scw]
type = s3
provider = Scaleway
region = fr-par
endpoint = s3.fr-par.scw.cloud
env_auth = true
```

```bash
rclone copy ./data scw:boutique-data/raw --transfers 16 --progress
rclone check ./data scw:boutique-data/raw
```
