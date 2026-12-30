---
title: InterLink
subgroup: Réseau
statut: GA
gcp: Cloud Interconnect
docs:
  Documentation: https://www.scaleway.com/en/docs/interlink/
  FAQ: https://www.scaleway.com/en/docs/interlink/faq/
---

## Ce que c'est

Liaison **privée et dédiée** entre une infrastructure extérieure et un [VPC](#vpc), hors Internet public.

| Formule | Principe | Débits |
|---|---|---|
| **Hosted** | raccordement par un partenaire | 50 Mbit/s à 25 Gbit/s |
| **Self-hosted** | liaison physique propre, demandée au service commercial, découpable en plusieurs InterLinks | port de 1, 10 ou 100 Gbit/s |

Débit garanti, ni frais de sortie ni frais d'installation chez Scaleway (le partenaire facture les siens). Prix hébergé HT par mois : 79 € (50 Mbit/s), 399 € (1 Gbit/s), 2 499 € (10 Gbit/s). Les échanges de routes passent par des **routing policies**.

## À quoi ça sert

Hybride à fort volume, latence stable, exigences de non-exposition à Internet.

**À éviter** pour de petits volumes : [Site-to-Site VPN](#site-to-site-vpn).

## Piloter

- **CLI** : `scw interlink` (`pop list`, `partner list`, `link create`, `routing-policy`).
- **Terraform** : `scaleway_interlink_link`, `scaleway_interlink_routing_policy`.
- **API** : InterLink, régionale.

## Venant de GCP

**Partner Interconnect** correspond à l'offre hébergée, **Dedicated Interconnect** à l'offre *self-hosted*.

## Alternatives en logiciel libre

Aucune : il s'agit d'une liaison physique. **FRRouting** (GPL) assure le routage BGP côté client.
