---
title: Container Registry
subgroup: Outils
statut: GA
gcp: Artifact Registry
docs:
  Page produit: https://www.scaleway.com/en/container-registry/
  Documentation: https://www.scaleway.com/en/docs/container-registry/
  FAQ: https://www.scaleway.com/en/docs/container-registry/faq/
  API: https://www.scaleway.com/en/developers/api/registry
---

## Ce que c'est

Registre d'**images de conteneur**, organisé en *namespaces*, régional (Paris, Amsterdam, Varsovie). Chaque image est privée ou publique.

| | Stockage | Sortie de données |
|---|---|---|
| Images privées | 0,027 € par Go et par mois | gratuite dans la région, 0,033 € par Go entre régions |
| Images publiques | gratuit jusqu'à 75 Go | gratuite |

Entrée gratuite. Adresse : `rg.REGION.scw.cloud/NAMESPACE/IMAGE`.

## À quoi ça sert

Fournir les images de [Kapsule](#kapsule), [Serverless Containers](#serverless-containers) et [Jobs](#serverless-jobs).

> [!TIP]
> Garder le registre dans la même région que ce qui le consomme : pas de coût de sortie.

## Piloter

- **CLI** : `scw registry` (`namespace`, `image`, `tag`, `login`).
- **Terraform** : `scaleway_registry_namespace`.
- **API** : Registry, régionale.

```bash
docker login rg.fr-par.scw.cloud/NAMESPACE -u nologin --password-stdin <<< "$SCW_SECRET_KEY"
docker push rg.fr-par.scw.cloud/NAMESPACE/app:1.0
```

## Venant de GCP

Limité aux images de conteneur : pas de dépôts Python, npm ou Maven comme dans Artifact Registry, ni d'analyse de vulnérabilités intégrée.

## Alternatives en logiciel libre

- **Harbor** : registre avec analyse (Apache 2.0).
- **Zot** : registre OCI léger (Apache 2.0).
