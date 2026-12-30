---
title: Terraform, bases de données
docs:
  Terraform/OpenTofu for Scaleway - Quickstart: https://www.scaleway.com/en/docs/terraform/quickstart/
  Terraform scaleway_rdb_database: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/rdb_database.md
  Terraform scaleway_rdb_instance: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/rdb_instance.md
  Terraform scaleway_rdb_privilege: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/rdb_privilege.md
  Terraform scaleway_rdb_user: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/rdb_user.md
---

```hcl
resource "random_password" "db" {
  length  = 24
  special = true
}

resource "scaleway_rdb_instance" "boutique" {
  name               = "boutique"
  node_type          = "DB-POP2-2C-8G"
  engine             = "PostgreSQL-16"
  is_ha_cluster      = true
  user_name          = "admin"
  password           = random_password.db.result
  encryption_at_rest = true

  private_network {
    pn_id       = scaleway_vpc_private_network.data.id
    enable_ipam = true
  }
}

resource "scaleway_rdb_database" "app" {
  instance_id = scaleway_rdb_instance.boutique.id
  name        = "app"
}

resource "scaleway_rdb_user" "app" {
  instance_id = scaleway_rdb_instance.boutique.id
  name        = "app"
  password    = random_password.db.result
  is_admin    = false
}

resource "scaleway_rdb_privilege" "app" {
  instance_id   = scaleway_rdb_instance.boutique.id
  user_name     = scaleway_rdb_user.app.name
  database_name = scaleway_rdb_database.app.name
  permission    = "readwrite"
}
```

En production, donner un mot de passe distinct à chaque utilisateur, ajouter `prevent_destroy`, et se rappeler que les
mots de passe sont lisibles dans l'état.
