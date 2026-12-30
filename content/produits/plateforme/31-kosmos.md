---
title: Kubernetes Kosmos
subgroup: Conteneurs
statut: GA
gcp: GKE attached clusters / GDC (rapprochement partiel)
docs:
  Documentation: https://www.scaleway.com/en/docs/kubernetes/
  Kapsule ou Kosmos: https://www.scaleway.com/en/docs/kubernetes/concepts/understanding-differences-kapsule-kosmos/
  Créer un cluster Kosmos: https://www.scaleway.com/en/docs/kubernetes/setup-lifecycle/create-kosmos-cluster/
---

## Ce que c'est

Variante **multi-cloud** de [Kapsule](#kapsule) : le control plane est chez Scaleway, les nœuds sont des Instances Scaleway (*pools internes*) ou **n'importe quelle machine** (*pools externes* : autre fournisseur, Elastic Metal, serveurs sur site).

| | Kapsule | Kosmos |
|---|---|---|
| Nœuds | Instances Scaleway | Instances et machines externes |
| Répartition | zones d'une région | multi-région, multi-cloud |
| Réseau | Cilium ou Calico, VPC | **Kilo**, sans intégration VPC |
| Autoscaling, autoheal, volumes persistants | oui | pools internes seulement |
| Mise à niveau | gérée | manuelle sur les nœuds externes |
| Control plane mutualisé gratuit | oui | non |

Control plane : 0,14 €/h en mutualisé, de 0,25 à 0,49 €/h en dédié (prix catalogue hors taxes). Les nœuds externes ne sont pas facturés au nœud.

## À quoi ça sert

- Réunir sur un seul cluster des machines de plusieurs fournisseurs ou sites.
- Rattacher des GPU ou des serveurs possédés par ailleurs.

**À éviter** si tout tourne chez Scaleway : [Kapsule](#kapsule) est plus complet et moins cher.

## Piloter

Mêmes commandes `scw k8s` et ressources `scaleway_k8s_*` que Kapsule, avec un cluster de type Kosmos et des pools externes ; un script d'installation rattache chaque nœud externe.

## Venant de GCP

Google part de l'autre sens : des clusters extérieurs rattachés à une flotte. Kosmos étend un seul cluster à des nœuds extérieurs.

## Alternatives en logiciel libre

- **k3s** avec **Kilo** pour un cluster à nœuds répartis.
- **Karmada** : fédération de plusieurs clusters (CNCF).
