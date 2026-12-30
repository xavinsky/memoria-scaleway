---
title: Provider Terraform et OpenTofu
subgroup: Infrastructure as Code
statut: GA
gcp: Provider google
docs:
  Documentation du provider: https://registry.terraform.io/providers/scaleway/scaleway/latest/docs
  Dépôt: https://github.com/scaleway/terraform-provider-scaleway
---

## Ce que c'est

Fournisseur officiel `scaleway/scaleway`, utilisable avec **Terraform** et **OpenTofu**, couvrant l'essentiel des produits.

```hcl
terraform {
  required_providers {
    scaleway = { source = "scaleway/scaleway" }
  }
}

provider "scaleway" {
  region = "fr-par"
  zone   = "fr-par-2"
}
```

Identifiants, par priorité : variables d'environnement (`SCW_ACCESS_KEY`, `SCW_SECRET_KEY`), valeurs statiques, fichier de configuration partagé avec le [CLI](#cli-scw).

## À quoi ça sert

Toute infrastructure qui doit durer ou être reproduite.

> [!WARNING]
> Ne pas écrire les clés dans le code. L'état contient des secrets : le stocker dans un bucket privé à accès restreint.

## Piloter

`terraform init`, `plan`, `apply` (ou `tofu`). État distant possible dans [Object Storage](#object-storage) par le *backend* `s3`.

## Venant de GCP

Même démarche que le provider `google`. Scaleway publie aussi un provider **Pulumi** maintenu par la communauté, un provider **Crossplane**, **Cluster API** et un plugin **Packer**.

## Alternatives en logiciel libre

- **OpenTofu** (MPL 2.0) : préférer à Terraform, passé sous licence BSL.
- **Ansible** : configuration des machines (GPL).
