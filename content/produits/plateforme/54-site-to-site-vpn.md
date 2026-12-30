---
title: Site-to-Site VPN
subgroup: Réseau
statut: GA
gcp: Cloud VPN
docs:
  Documentation: https://www.scaleway.com/en/docs/site-to-site-vpn/
  Comprendre le VPN: https://www.scaleway.com/en/docs/site-to-site-vpn/reference-content/understanding-s2svpn/
---

## Ce que c'est

Tunnel **IPsec** (IKEv2, ESP) entre un [VPC](#vpc) et un réseau distant : site, bureau ou autre cloud.

- Objets : **VPN gateway** (zonale), **customer gateway**, **connection**, **routing policy**.
- Routage **dynamique BGP seulement** (pas de routes statiques). Toutes les routes sont bloquées tant qu'une *routing policy* ne les autorise pas ; 512 préfixes appris par connexion au plus.
- Haute disponibilité : deux passerelles dans deux zones et deux tunnels.

| Passerelle | Débit | Connexions | Prix HT par heure |
|---|---|---|---|
| XXS | 100 Mbit/s | 2 | 0,081 € |
| XS | 200 Mbit/s | 2 | 0,136 € |
| S | 350 Mbit/s | 4 | 0,190 € |
| M | 700 Mbit/s | 8 | 0,273 € |
| L | 1,5 Gbit/s | 16 | 0,410 € |
| XL | 3 Gbit/s | 32 | 0,684 € |
| XXL | 6,4 Gbit/s | 64 | 1,095 € |

Trafic illimité.

## À quoi ça sert

Architectures hybrides et multi-cloud.

**À éviter** quand il faut un débit garanti et une faible latence : [InterLink](#interlink).

## Piloter

- **CLI** : `scw s2s-vpn` (`vpn-gateway`, `customer-gateway`, `connection`, `routing-policy`).
- **Terraform** : `scaleway_s2s_vpn_gateway`, `..._customer_gateway`, `..._connection`, `..._routing_policy`.
- **API** : Site-to-Site VPN, régionale.

## Venant de GCP

Correspond à **HA VPN** avec Cloud Router, sans routeur séparé ni routage statique.

## Alternatives en logiciel libre

- **strongSwan** : IPsec (GPL).
- **WireGuard** : tunnel chiffré plus simple, hors IPsec.
