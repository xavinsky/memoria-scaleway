---
title: Terraform, squelette
docs:
  Terraform/OpenTofu for Scaleway - Quickstart: https://www.scaleway.com/en/docs/terraform/quickstart/
  Terraform scaleway_iam_application: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/iam_application.md
  Terraform scaleway_iam_policy: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/iam_policy.md
  Terraform scaleway_object_bucket: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/object_bucket.md
  Terraform scaleway_vpc_private_network: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/vpc_private_network.md
---

```hcl
terraform {
  required_providers {
    scaleway = { source = "scaleway/scaleway" }
  }
}

provider "scaleway" {
  region     = "fr-par"
  zone       = "fr-par-2"
  project_id = var.project_id
}

resource "scaleway_vpc_private_network" "app" {
  name = "app"
}

resource "scaleway_object_bucket" "donnees" {
  name = "boutique-donnees"
  versioning {
    enabled = true
  }
}

resource "scaleway_iam_application" "api" {
  name = "api-boutique"
}

resource "scaleway_iam_policy" "api" {
  name           = "api-boutique"
  application_id = scaleway_iam_application.api.id
  rule {
    project_ids          = [var.project_id]
    permission_set_names = ["ObjectStorageFullAccess"]
  }
}
```

```bash
tofu init && tofu plan -out=plan && tofu apply plan
```

Les identifiants viennent des variables `SCW_*` ou du fichier de configuration.
