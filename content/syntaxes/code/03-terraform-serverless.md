---
title: Terraform, conteneurs, jobs et Kapsule
docs:
  Terraform/OpenTofu for Scaleway - Quickstart: https://www.scaleway.com/en/docs/terraform/quickstart/
  Terraform scaleway_container: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/container.md
  Terraform scaleway_container_namespace: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/container_namespace.md
  Terraform scaleway_job_definition: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/job_definition.md
  Terraform scaleway_k8s_cluster: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/k8s_cluster.md
  Terraform scaleway_k8s_pool: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/k8s_pool.md
---

```hcl
resource "scaleway_container_namespace" "boutique" {
  name = "boutique"
}

resource "scaleway_container" "api" {
  name               = "api"
  namespace_id       = scaleway_container_namespace.boutique.id
  image              = var.image
  port               = 8080
  cpu_limit          = 1000
  memory_limit_bytes = 2048000000
  min_scale          = 1
  max_scale          = 10
  timeout            = 60

  environment_variables = {
    "LOG_LEVEL" = "info"
  }
  secret_environment_variables = {
    "DB_PASSWORD" = var.db_password
  }
}

resource "scaleway_job_definition" "export" {
  name         = "export-nocturne"
  image_uri    = var.image_job
  cpu_limit    = 2000
  memory_limit = 4096
  timeout      = "1h"

  env = {
    CIBLE : "s3://boutique-data/raw/"
  }

  cron {
    schedule = "0 2 * * *"
    timezone = "Europe/Paris"
  }
}
```

## Kapsule

```hcl
resource "scaleway_k8s_cluster" "principal" {
  name                        = "boutique"
  version                     = var.version_k8s
  cni                         = "cilium"
  private_network_id          = scaleway_vpc_private_network.app.id
  delete_additional_resources = false
}

resource "scaleway_k8s_pool" "defaut" {
  cluster_id  = scaleway_k8s_cluster.principal.id
  name        = "defaut"
  node_type   = "PRO2-S"
  size        = 2
  min_size    = 2
  max_size    = 6
  autoscaling = true
  autohealing = true
}
```
