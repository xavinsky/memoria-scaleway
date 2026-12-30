---
title: Public Gateway
subgroup: Réseau
statut: GA
gcp: Cloud NAT
docs:
  Documentation: https://www.scaleway.com/en/docs/public-gateways/
  Comprendre les Public Gateways: https://www.scaleway.com/en/docs/public-gateways/reference-content/understanding-public-gateways/
---

## Ce que c'est

Passerelle managée et zonale entre un [Private Network](#vpc) et Internet :

- **NAT dynamique** sortant, avec annonce d'une route par défaut ;
- **NAT statique** entrant, port par port ;
- **bastion SSH** avec les clés du Project et liste d'IP autorisées.

**IPv4 seulement** ; environ 100 000 paquets par seconde au plus, quelle que soit la taille.

| Taille | Prix HT par heure |
|---|---|
| S | 0,026 € |
| M | 0,095 € |
| L | 0,439 € |
| XL | 0,949 € |

Adresse IPv4 en plus : 0,005 € par heure.

## À quoi ça sert

Donner un accès sortant à des ressources sans adresse publique et les administrer par bastion.

**À éviter** pour exposer un service de production : un [Load Balancer](#load-balancer). Le NAT statique n'est pas compatible avec les bases managées PostgreSQL et MySQL.

## Piloter

- **CLI** : `scw vpc-gw`.
- **Terraform** : `scaleway_vpc_public_gateway`, `scaleway_vpc_gateway_network`.
- **API** : Public Gateway, zonale.

## Venant de GCP

Réunit **Cloud NAT** et un bastion (rôle d'**IAP TCP forwarding**). C'est une ressource zonale dimensionnée, à choisir et à payer à l'heure.

## Alternatives en logiciel libre

- **OPNsense** (BSD) : passerelle, NAT et pare-feu.
- **nftables** sur une Instance.
