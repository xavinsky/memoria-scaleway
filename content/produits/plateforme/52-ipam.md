---
title: IPAM et adresses IP
subgroup: Réseau
aka: Flexible IPs
statut: GA
gcp: Adresses IP réservées
docs:
  Documentation: https://www.scaleway.com/en/docs/ipam/
  Comprendre IPAM: https://www.scaleway.com/en/docs/ipam/reference-content/understanding-ipam/
---

## Ce que c'est

Gestionnaire central des adresses IP des ressources. Une adresse **réservée** a son propre cycle de vie : elle reste à l'Organization jusqu'à sa libération, même si la ressource est supprimée.

| Source | Portée |
|---|---|
| IP privée | un Private Network |
| IP publique zonale | une zone |
| IP publique régionale | une région |

Les anciennes *Flexible IPs* de l'API Instances se migrent vers IPAM sans changer d'adresse.

Prix HT par heure : IPv4 zonale 0,005 €, IPv4 régionale 0,008 € ; IPv6 et adresses privées gratuites.

## À quoi ça sert

Garder des adresses stables, préparer un plan d'adressage, savoir qui utilise quoi.

> [!WARNING]
> Une IPv4 publique détachée reste facturée : la libérer si elle ne sert plus.

## Piloter

- **CLI** : `scw ipam ip`.
- **Terraform** : `scaleway_ipam_ip`.
- **API** : IPAM, régionale.

## Venant de GCP

Couvre les adresses internes et externes réservées, avec une vue centrale.

## Alternatives en logiciel libre

- **NetBox** : inventaire et IPAM (Apache 2.0).
