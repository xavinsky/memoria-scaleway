---
title: Concevoir le réseau
docs:
  VPC - Concepts: https://www.scaleway.com/en/docs/vpc/concepts/
  Understanding Network ACLs: https://www.scaleway.com/en/docs/vpc/reference-content/understanding-nacls/
  Understanding VPC routing: https://www.scaleway.com/en/docs/vpc/reference-content/understanding-routing/
  Load Balancers - Concepts: https://www.scaleway.com/en/docs/load-balancer/concepts/
  Terraform scaleway_instance_security_group: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/instance_security_group.md
  Terraform scaleway_vpc: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/vpc.md
  Terraform scaleway_vpc_gateway_network: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/vpc_gateway_network.md
  Terraform scaleway_vpc_private_network: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/vpc_private_network.md
  Terraform scaleway_vpc_public_gateway: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/vpc_public_gateway.md
---

```
Internet ─> Edge Services (cache, WAF) ─> Load Balancer ─┐
                                                         ▼
                              VPC ── Private Network « app »  : Instances, Kapsule
                                  └─ Private Network « data » : bases
                   sortie : Public Gateway
```

| Besoin | Service |
|---|---|
| Isoler et relier les ressources | [VPC et Private Networks](#vpc) |
| Sortie internet sans adresse publique, bastion SSH | [Public Gateway](#public-gateway) |
| Entrée web | [Load Balancer](#load-balancer), [Edge Services](#edge-services) |
| Autre VPC | [VPC Peering](#vpc-peering) |
| Site distant | [Site-to-Site VPN](#site-to-site-vpn), [InterLink](#interlink) |
| Noms | [Domains and DNS](#domains-dns), DNS interne `.internal` |

## Règles

- Bases et services internes **sans point d'accès public**.
- Un plan d'adressage sans recouvrement dès le départ : peering et VPN l'exigent.
- Le VPC est **régional** : une autre région, c'est un autre VPC.

## Filtrer

| Où | Outil | Défaut |
|---|---|---|
| Interface d'une Instance | **security group** | à régler : refuser l'entrée |
| Entre Private Networks | **Network ACL** (sans état) | tout passe |
| Point d'accès public d'une base | ACL d'IP | ouvert à tous sur une instance neuve |
| Web | WAF d'Edge Services | inactif |

## En Terraform

```hcl
resource "scaleway_vpc" "principal" {
  name = "boutique"
}

resource "scaleway_vpc_private_network" "app" {
  name   = "app"
  vpc_id = scaleway_vpc.principal.id
  ipv4_subnet {
    subnet = "172.16.0.0/22"
  }
}

resource "scaleway_vpc_public_gateway" "sortie" {
  name = "sortie"
  type = "VPC-GW-S"
}

resource "scaleway_vpc_gateway_network" "app" {
  gateway_id         = scaleway_vpc_public_gateway.sortie.id
  private_network_id = scaleway_vpc_private_network.app.id
  enable_masquerade  = true
  ipam_config {
    push_default_route = true
  }
}

resource "scaleway_instance_security_group" "web" {
  inbound_default_policy = "drop"
  inbound_rule {
    action = "accept"
    port   = 443
  }
}
```

## Limites

- Public Gateway : IPv4 seulement, environ 100 000 paquets par seconde, zonale.
- Les produits serverless et certaines bases n'ont pas toutes les fonctions du VPC : vérifier la fiche.
