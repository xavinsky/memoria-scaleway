---
title: Artifact Registry
subgroup: Livraison
statut: bêta privée
gcp: Artifact Registry
docs:
  CLI: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/artifact-registry.md
---

## Ce que c'est

Registre d'artefacts exposé par l'API et le CLI, distinct du [Container Registry](#container-registry).

| Niveau | Contenu |
|---|---|
| **Registry** | point d'entrée avec son nom d'hôte |
| **Namespace** | regroupement, avec sa clé de chiffrement |
| **Repository** | dépôt |
| **Artifact** | version identifiée par son empreinte, avec des *tags* |

- Chiffrement par une clé [Key Manager](#key-manager), par défaut ou par *namespace*.
- API `v1alpha1`. Le CLI ne propose que la région `it-mil`.

> [!PREVERSION]
> Ni page de documentation, ni tarif au catalogue : ne rien construire dessus sans confirmation de Scaleway.

## À quoi ça sert

À suivre. Pour les images de conteneurs, utiliser le [Container Registry](#container-registry).

## Piloter

- **CLI** : `scw artifact-registry registry`, `namespace`, `repository`, `artifact`.
- **SDK Python** : `scaleway.artifactregistry.v1alpha1`.

## Venant de GCP

Porte le même nom que le produit de Google ; les formats de paquets pris en charge ne sont pas documentés.

## Alternatives en logiciel libre

- **Zot** : registre OCI léger (Apache 2.0).
- **Pulp** : dépôts de paquets de plusieurs formats (GPL).
