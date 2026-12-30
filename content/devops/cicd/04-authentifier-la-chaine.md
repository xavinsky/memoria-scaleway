---
title: Authentifier la chaîne
docs:
  How to create an IAM application: https://www.scaleway.com/en/docs/iam/principals/create-application/
  How to create API keys: https://www.scaleway.com/en/docs/iam/credentials/create-api-keys/
  Permission sets: https://www.scaleway.com/en/docs/iam/policies-permissions/permission-sets/
  Terraform scaleway_iam_api_key: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/iam_api_key.md
  Terraform scaleway_iam_application: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/iam_application.md
  Terraform scaleway_iam_policy: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/iam_policy.md
---

Aucune **fédération d'identité de charge de travail** (OIDC) n'est documentée : la fédération d'IAM porte sur la
connexion des personnes. La CI utilise donc une **clé d'API**, à encadrer.

## Créer l'identité

```hcl
resource "scaleway_iam_application" "ci" {
  name = "ci-boutique-prod"
}

resource "scaleway_iam_policy" "ci" {
  name           = "ci-boutique-prod"
  application_id = scaleway_iam_application.ci.id
  rule {
    project_ids          = [var.project_id]
    permission_set_names = ["ContainerRegistryFullAccess", "ContainersFullAccess"]
  }
}

resource "scaleway_iam_api_key" "ci" {
  application_id = scaleway_iam_application.ci.id
  expires_at     = var.expiration
}
```

> [!WARNING]
> La clé secrète est enregistrée dans l'état Terraform : protéger le bucket d'état, ou créer la clé hors Terraform.

## Limiter le risque

1. Une application par dépôt **et** par environnement.
2. Policy limitée au Project et aux seuls *permission sets* utiles.
3. Condition sur l'adresse IP quand les runners ont une adresse fixe.
4. Expiration courte, renouvellement planifié : créer la nouvelle, mettre à jour la CI, supprimer l'ancienne.
5. Variables protégées, réservées aux branches de livraison ; aucune pour les demandes de fusion externes.
6. Suivre l'usage dans [Audit Trail](#audit-trail).

> [!TIP]
> En [GitOps](#deployer), la CI n'a besoin que d'écrire dans le registre.
