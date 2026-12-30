---
title: Scaleway CLI
subgroup: Outils
statut: GA
gcp: gcloud
docs:
  Documentation: https://www.scaleway.com/en/developers/cli
  Dépôt: https://github.com/scaleway/scaleway-cli
---

## Ce que c'est

`scw`, outil en ligne de commande (version 2) pour l'ensemble des produits. Binaire unique pour Linux, macOS et Windows ; paquets Homebrew, Arch et Chocolatey.

```bash
curl https://www.scaleway.com/en/developers/cli | sh
scw init
```

- `scw init` crée le profil (clé d'API, Organization, Project) et la complétion ; plusieurs **profils** possibles.
- Syntaxe `scw PRODUIT RESSOURCE VERBE clé=valeur`.
- Sortie JSON avec `-o json`.
- Fonctions en bêta activées par `SCW_ENABLE_BETA=1`.
- `scw mcp` : serveur **MCP** exposant les commandes à un agent d'IA.
- `scw object` : aide à la configuration des clients S3.

## À quoi ça sert

Exploration, scripts, intégration continue.

**À éviter** pour décrire une infrastructure durable : [Terraform](#terraform).

## Piloter

```bash
scw instance server list zone=fr-par-2 -o json
```

## Venant de GCP

Équivalent de `gcloud`, avec des arguments en `clé=valeur` et non en options `--`. La zone ou la région se passe par `zone=` et `region=`.

## Alternatives en logiciel libre

Le CLI est lui-même sous licence libre (Apache 2.0).
