---
title: Régions, zones et résilience
docs:
  Clusters for Apache Kafka® - Concepts: https://www.scaleway.com/en/docs/clusters-for-kafka/concepts/
  Managed Database for PostgreSQL and MySQL FAQ: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/faq/
---

| Région | Zones |
|---|---|
| Paris `fr-par` | `fr-par-1`, `fr-par-2`, `fr-par-3` |
| Amsterdam `nl-ams` | `nl-ams-1`, `nl-ams-2`, `nl-ams-3` |
| Varsovie `pl-waw` | `pl-waw-1`, `pl-waw-2`, `pl-waw-3` |
| Milan `it-mil` | selon le produit |

Tous les produits ne sont pas partout : la disponibilité est dans chaque fiche.

## Portée des ressources

| Portée | Exemples | Conséquence de la perte d'une zone |
|---|---|---|
| Zonale | Instances, Block Storage, Load Balancer | la ressource est indisponible |
| Régionale | Object Storage Multi-AZ, VPC, Private Network | le service continue |

## Concevoir

1. **Applications** : répartir Instances ou nœuds sur plusieurs zones, avec un répartiteur par zone ou un pool Kapsule
   multi-zones.
2. **Données** : vérifier ce que « haute disponibilité » couvre pour chaque base ([PostgreSQL](#postgresql-mysql)) et
   [Kafka](#kafka) ; un réplica dans la même zone ne protège pas de sa perte.
3. **Sauvegardes** : copiées dans une autre région.
4. **Reprise** : infrastructure en [Terraform](#terraform), restauration essayée et chronométrée.

Il n'y a ni répartiteur global ni base répliquée entre régions de façon managée : le multi-région est à construire.
