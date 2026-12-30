---
title: Object Storage
subgroup: Stockage objet
statut: GA
gcp: Cloud Storage
docs:
  Page produit: https://www.scaleway.com/en/object-storage/
  Documentation: https://www.scaleway.com/en/docs/object-storage/
  Fonctionnement: https://www.scaleway.com/en/docs/object-storage/concepts/understanding-object-storage/
  Performances et limites: https://www.scaleway.com/en/docs/object-storage/concepts/object-storage-performance/
  Classes de stockage: https://www.scaleway.com/en/docs/object-storage/storage-classes/understanding-storage-classes/
  Cycle de vie: https://www.scaleway.com/en/docs/object-storage/storage-classes/lifecycle-rules/
  Chiffrement: https://www.scaleway.com/en/docs/object-storage/data-protection/understanding-encryption/
  Contrôle d'accès: https://www.scaleway.com/en/docs/object-storage/access-control/understanding-access-control/
  Opérations S3 prises en charge: https://www.scaleway.com/en/docs/object-storage/api-clients/s3-api-support/
  Tarifs: https://www.scaleway.com/en/pricing/storage/
---

## Ce que c'est

Stockage d'objets **compatible avec l'API Amazon S3** : des *buckets* à plat, des objets lus et écrits en entier par HTTPS. Cohérence **lecture après écriture** sur les `PUT` et `DELETE`, y compris pour les listes.

### Classes de stockage

| Classe | Nom S3 | Résilience | Lecture |
|---|---|---|---|
| Standard Multi-AZ | `STANDARD` | 3 zones d'une région | immédiate |
| Standard One Zone | `ONEZONE_IA` | 3 racks d'une zone | immédiate |
| Glacier | `GLACIER` | centre souterrain DC4, à Paris | après restauration |

- Les transitions vont seulement du plus chaud au plus froid. Depuis Glacier, on restaure vers Multi-AZ ; le démarrage de la restauration prend de quelques minutes à 24 heures pour un objet de plus de 1 Mo.
- Règles de **cycle de vie** évaluées une fois par jour à 00:00 UTC : au moins **30 jours** avant One Zone et **90 jours** avant Glacier ; elles couvrent aussi les versions non courantes et les envois multipart abandonnés.
- Glacier est accessible depuis Paris et Amsterdam, pas depuis Varsovie, et ses données sont conservées à Paris quelle que soit la région du bucket.

### Protection et accès

- **Versioning** et **Object Lock** (WORM) en mode *governance* ou *compliance*, plus *legal hold*. Une fois activé, Object Lock ne se désactive pas.
- **Chiffrement** au choix : **SSE-ONE** (clés Scaleway, équivalent SSE-S3), **SSE-KMS** (clé dans [Key Manager](#key-manager)) ou **SSE-C** (clé fournie à chaque requête). TLS 1.2 et 1.3 ; TLS peut être imposé par politique de bucket.
- **Accès** en couches : permissions [IAM](#iam) au niveau du projet, **politiques de bucket**, ACL et visibilité, URL présignées, CORS.
- **Accès privé** depuis un [VPC](#vpc) (`s3-vpc.<REGION>.scw.eu`), en bêta publique au niveau du VPC ; point d'accès public `s3.<REGION>.scw.cloud`.
- **Écritures conditionnelles**, qui permettent notamment le verrou d'état Terraform.
- Hébergement de **site statique**.
- Certification **HDS** dans la région de Paris.

> [!WARNING]
> Dès qu'un bucket porte une politique, seules les actions qu'elle autorise explicitement passent : un principal autorisé par IAM mais absent de la politique perd l'accès au bucket.

### Limites

| Élément | Limite |
|---|---|
| Objet | 5 To en multipart, 5 Go en un seul `PUT` |
| Parties d'un envoi multipart | 1 000, de 5 Mo à 5 Go |
| Buckets par projet | 100 par défaut, jusqu'à 1 000 |
| Versions par objet | 1 000 |
| Débit par connexion | 3 000 `GET`/`HEAD` par seconde, 1 000 pour les autres opérations |

Un bucket monte à des dizaines de milliers de requêtes par seconde avec des préfixes de clés bien répartis et une montée en charge progressive. Aucune performance n'est garantie contractuellement.

Notifications de bucket : non disponibles (annoncées « en développement » dans la liste des opérations S3).

### Facturation

Hors taxes, au Go stocké (toute heure commencée est due) :

| Classe | Prix catalogue | Ordre de grandeur mensuel |
|---|---|---|
| Multi-AZ | 0,000022 € / Go / heure | 0,016 € |
| One Zone | 0,000011 € / Go / heure | 0,008 € |
| Glacier | 0,000082 € / Go / jour | 0,0025 € |

Sortie vers Internet : 75 Go gratuits par mois puis 0,01 € par Go. Trafic entre régions : 0,01 € par Go ; gratuit à l'intérieur d'une région. Restauration Glacier : 0,009 € par Go. Essai : 750 Go pendant 90 jours.

## À quoi ça sert

- Lac de données, zone d'atterrissage des ingestions, fichiers Parquet ou Iceberg.
- Sauvegardes et archives, avec Object Lock contre les rançongiciels.
- Médias et sites statiques, derrière [Edge Services](#edge-services) pour le cache et le domaine.
- Jeux de données et modèles d'entraînement.

**À éviter** pour des données modifiées en place (bases, volumes de démarrage) : [Block Storage](#block-storage). Pour un système de fichiers partagé : [File Storage](#file-storage).

## Piloter

- **Outils S3** : AWS CLI, rclone, s3cmd, MinIO Client. `scw object config install` génère leur configuration.
- **CLI** : `scw object bucket`, `bucket-policy`, `bucket-lifecycle`, `bucket-cors`.
- **Terraform** : `scaleway_object_bucket`, `scaleway_object`, `..._bucket_policy`, `..._bucket_lock_configuration`, `..._server_side_encryption_configuration`, `..._website_configuration`.

```python
import boto3

s3 = boto3.client("s3", region_name="fr-par", endpoint_url="https://s3.fr-par.scw.cloud",
                  aws_access_key_id="ACCESS_KEY", aws_secret_access_key="SECRET_KEY")
s3.upload_file("ventes.parquet", "BUCKET", "raw/ventes.parquet")
url = s3.generate_presigned_url("get_object", Params={"Bucket": "BUCKET", "Key": "raw/ventes.parquet"}, ExpiresIn=3600)
```

## Venant de GCP

- Correspond à **Cloud Storage** : Multi-AZ joue le rôle d'un bucket régional Standard, One Zone d'un stockage zonal, Glacier d'Archive (avec une restauration asynchrone, alors qu'Archive se lit immédiatement).
- L'API native est **S3**, pas l'API JSON de Google : `boto3` à la place de `google-cloud-storage`.
- **Pas de multirégion** : la copie vers une autre région est à la charge du client.
- Pas de notifications vers une file à l'écriture d'un objet, contrairement aux notifications Pub/Sub de Cloud Storage : prévoir un balayage planifié ou un message émis par le producteur.

## Alternatives en logiciel libre

- **Ceph** (RADOS Gateway) : stockage objet S3 distribué.
- **SeaweedFS** : stockage objet et fichiers, léger.
- **Garage** : stockage S3 géo-distribué pour petites infrastructures (AGPL).
- **rclone** : copie et synchronisation entre fournisseurs.
