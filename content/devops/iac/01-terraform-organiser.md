---
title: Organiser Terraform ou OpenTofu
docs:
  Terraform/OpenTofu for Scaleway - Quickstart: https://www.scaleway.com/en/docs/terraform/quickstart/
  Using conditional writes: https://www.scaleway.com/en/docs/object-storage/objects/conditional-writes/
  Dépôt terraform-provider-scaleway/tree/main/docs: https://github.com/scaleway/terraform-provider-scaleway/tree/main/docs
---

Fournisseur : [scaleway/scaleway](#terraform). Squelette dans [Terraform, squelette](#terraform-squelette).

```
infra/
  modules/
    reseau/        VPC, Private Networks, Public Gateway
    base/          base managée, sauvegardes, secret
    application/   conteneur ou pool, identité IAM, DNS
  envs/
    dev/           un état et un Project par environnement
    prod/
```

## État distant sur l'Object Storage

```hcl
terraform {
  backend "s3" {
    bucket       = "boutique-etat-terraform"
    key          = "prod/terraform.tfstate"
    region       = "fr-par"
    endpoints    = { s3 = "https://s3.fr-par.scw.cloud" }
    use_lockfile = true      # verrou par écriture conditionnelle S3

    skip_credentials_validation = true
    skip_region_validation      = true
    skip_requesting_account_id  = true
    skip_metadata_api_check     = true
    skip_s3_checksum            = true
  }
}
```

- Bucket privé, **versionné**, créé une fois à part.
- `use_lockfile` crée un objet avec `If-None-Match`, que l'[Object Storage](#object-storage) prend en charge
  (Terraform 1.10 et plus). Vérifier qu'un second `apply` simultané est bien refusé.
- Identifiants S3 par `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY`, valant la clé Scaleway.

## Chaîne

| Moment | Commandes |
|---|---|
| Demande de fusion | `fmt -check`, `validate`, analyse, `plan` publié |
| Branche principale | `apply` du plan validé, un seul à la fois |
| Chaque nuit | `plan -detailed-exitcode` pour détecter la dérive |

## Règles

- Versions du fournisseur et des modules **épinglées**.
- `prevent_destroy` sur les bases et les buckets de données.
- Importer l'existant (`terraform import`) plutôt que recréer.
- Secrets dans [Secret Manager](#secret-manager), jamais dans les variables versionnées.

## Autres outils

**Pulumi**, **Crossplane** (ressources Scaleway depuis Kubernetes), **Ansible** pour configurer les machines,
**Packer** pour les images : Scaleway publie un greffon ou un fournisseur pour chacun.
