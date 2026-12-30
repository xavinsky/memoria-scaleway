---
title: L'API Scaleway
docs:
  Référence d'API: https://www.scaleway.com/en/developers/api
  API instance: https://www.scaleway.com/en/developers/api/instance
  How to create API keys: https://www.scaleway.com/en/docs/iam/credentials/create-api-keys/
---

Tout ce que fait la console passe par une API REST en JSON, sur un point d'entrée unique : `api.scaleway.com`.
Référence : [developers](https://www.scaleway.com/en/developers/api/).

## Forme des URL

| Portée | Forme | Exemples de produits |
|---|---|---|
| Zonale | `/{produit}/{version}/zones/{zone}/...` | Instances, Elastic Metal, Public Gateway |
| Régionale | `/{produit}/{version}/regions/{region}/...` | Kapsule, Serverless, bases managées |
| Globale | `/{produit}/{version}/...` | IAM, Billing |

Une liste ne porte que sur la zone ou la région demandée : parcourir chacune pour un inventaire complet.

## Versions

| Version | Signification |
|---|---|
| `v1` | stable |
| `v1beta1` | bêta |
| `v1alpha1` | expérimentale |

La version décrit la **stabilité de l'interface**, pas celle du produit : des produits en disponibilité générale ont
une API en `alpha`.

## Premier appel

```bash
curl -H "X-Auth-Token: $SCW_SECRET_KEY" \
  "https://api.scaleway.com/instance/v1/zones/fr-par-2/servers"
```

| Méthode | Usage |
|---|---|
| `GET` | lire, lister |
| `POST` | créer, déclencher une action |
| `PATCH` | modifier |
| `DELETE` | supprimer (réponse sans corps) |

## Pagination

Les listes se paginent avec `page` et `page_size` (100 au plus sur les API courantes) ; le total arrive dans la réponse
ou dans l'en-tête `X-Total-Count`. Certaines API récentes paginent par jeton.

## Identifiants

Les ressources ont un **UUID**, rattaché à un Project. Le **SRN** les désigne de façon universelle :

```
srn://key-manager.scw.eu/regions/fr-par/keys/UUID
srn://iam.scw.eu/applications/UUID
srn://object.scw.eu/buckets/nom-du-bucket
```

## Et les données ?

L'API de gestion crée les ressources. Pour les **données**, les services parlent des protocoles standard, avec leurs
propres points d'entrée et identifiants : [S3](#s3-code), [SQS, SNS, NATS, Kafka](#messagerie-code),
[OpenAI](#generative-apis-code), PostgreSQL.

## Parcourir une liste

```bash
page=1
while :; do
  lot=$(curl -sf -H "X-Auth-Token: $SCW_SECRET_KEY" \
    "https://api.scaleway.com/instance/v1/zones/fr-par-1/servers?page=$page&per_page=50")
  [ "$(jq '.servers | length' <<<"$lot")" -eq 0 ] && break
  jq -r '.servers[].name' <<<"$lot"
  page=$((page + 1))
done
```

Le nom du paramètre de taille de page varie : `per_page` pour l'API Instances, `page_size` pour la plupart des autres.

## Avant de coder

- Partir du contrat **OpenAPI** publié pour le produit : il fait foi sur les champs.
- Prévoir qu'une ressource soit dans un état **transitoire** après une création.
- Traiter les champs et valeurs d'énumération **inconnus** sans échouer, surtout en `alpha` et `beta`.

## Une API derrière les outils

| Outil | S'appuie sur |
|---|---|
| Console, `curl` | l'API REST `https://api.scaleway.com` |
| [CLI `scw`](#cli-scw) | SDK Go |
| Provider Terraform et OpenTofu | SDK Go |
| Provider Pulumi | pont vers le provider Terraform |
| SDK Python, Go, JavaScript | l'API REST |

L'API publique gère les **ressources**. Les **données** passent par des protocoles propres à chaque service, avec
leurs propres adresses : S3 (Object Storage), SQS et SNS (Queues, Topics and Events), NATS, Kafka, PostgreSQL et les
autres bases, API compatible OpenAI (`api.scaleway.ai`), API Kubernetes de chaque cluster. C'est pourquoi le CLI et le
provider Terraform embarquent aussi le SDK AWS, et le provider un client NATS.
