---
title: VPC Peering
subgroup: Réseau
statut: GA
gcp: VPC Network Peering
docs:
  Documentation: https://www.scaleway.com/en/docs/vpc-peering/
  Comprendre le peering: https://www.scaleway.com/en/docs/vpc-peering/reference-content/understanding-vpc-peering/
  Peering transitif: https://www.scaleway.com/en/docs/vpc-peering/reference-content/understanding-transitive-peering/
---

## Ce que c'est

Liaison privée entre deux [VPC](#vpc) de la même région, y compris de deux Organizations différentes. Chaque côté crée un **connecteur** vers l'identifiant du VPC de l'autre : la liaison n'existe que si les deux concordent.

- Les plages d'adresses des Private Networks ne doivent **pas se chevaucher**.
- Les **routes** ne sont pas créées automatiquement : chaque côté ajoute les siennes.
- **Peering transitif** désactivé par défaut, à activer à la création du VPC intermédiaire (irréversible), sur 4 VPC enchaînés au plus.
- Règles de routage entrant (*ingress rules*) disponibles.
- Prix catalogue : 0,02 € HT par heure.

## À quoi ça sert

Relier les Projects de plusieurs équipes, une topologie en étoile avec un VPC de services communs, un accès privé entre partenaires.

**À éviter** pour relier un site extérieur : [Site-to-Site VPN](#site-to-site-vpn) ou [InterLink](#interlink).

## Piloter

- **CLI** : `scw vpc` (connecteurs, `route create`, `ingress-rule`).
- **Terraform** : `scaleway_vpc_connector`, `scaleway_vpc_route`.
- **API** : VPC, régionale.

## Venant de GCP

Même principe d'accord réciproque. Il est payant à l'heure, limité à une région, et le transit est possible sur demande, ce que Google n'offre pas entre réseaux pairés.

## Alternatives en logiciel libre

- **WireGuard** : tunnels entre réseaux.
