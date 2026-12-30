---
title: VPC et Private Networks
subgroup: Réseau
statut: GA
gcp: VPC
docs:
  Documentation: https://www.scaleway.com/en/docs/vpc/
  Concepts: https://www.scaleway.com/en/docs/vpc/concepts/
  Routage: https://www.scaleway.com/en/docs/vpc/reference-content/understanding-routing/
  DNS interne: https://www.scaleway.com/en/docs/vpc/reference-content/dns/
  Network ACL: https://www.scaleway.com/en/docs/vpc/reference-content/understanding-nacls/
---

## Ce que c'est

Réseau privé **régional**. Un **VPC** contient des **Private Networks** (réseaux de couche 2 couvrant les zones de la région) auxquels on rattache les ressources.

- **DHCP** intégré, adresses gérées par [IPAM](#ipam).
- **DNS interne** : `NOM.NOM-DU-RESEAU.internal`.
- **Routage** entre Private Networks d'un VPC : routes automatiques et routes personnalisées.
- **Network ACL** : règles sans état entre Private Networks ; sans règle, tout passe.
- **Accès privé à l'Object Storage** [!PREVERSION].

Le VPC est gratuit.

### Quotas

256 VPC, 100 Private Networks par VPC et 255 par Organization ; 512 ressources Instances par Private Network, 250 machines physiques.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Isoler les bases et les services internes, séparer frontal et arrière, relier des sites (voir [Site-to-Site VPN](#site-to-site-vpn)).

**À éviter** : laisser les Network ACL vides quand une segmentation est attendue.

## Piloter

- **CLI** : `scw vpc` (`vpc`, `private-network`, `route`, `rule`).
- **Terraform** : `scaleway_vpc`, `scaleway_vpc_private_network`, `scaleway_vpc_route`, `scaleway_vpc_acl`.
- **API** : VPC, régionale.

## Venant de GCP

Le VPC de Google est **global** ; ici il est régional. Le filtrage se partage entre Network ACL (entre réseaux) et security groups (sur les Instances).

## Alternatives en logiciel libre

- **WireGuard** : réseau privé chiffré entre machines.
- **Open vSwitch** et **OVN** : réseaux virtuels (Apache 2.0).
