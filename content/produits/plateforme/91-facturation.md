---
title: Facturation et coûts
subgroup: Exploitation
statut: GA
gcp: Cloud Billing
docs:
  Documentation: https://www.scaleway.com/en/docs/billing/
  API: https://www.scaleway.com/en/developers/api/billing
---

## Ce que c'est

Facturation mensuelle à l'Organization, **en euros**, avec le détail par Project.

- **Budgets** et **alertes** de dépense avec notifications.
- **Savings Plans** : remise contre un engagement de dépense.
- Engagements contractuels consultables dans la console.
- **API FinOps** [!PREVERSION] : coûts par ressource.
- API de facturation : lignes de factures et de remises.

### Support

| Offre | Prix catalogue HT par mois |
|---|---|
| Basic | gratuit |
| Advanced | 50 € |
| Business | 250 € |
| Enterprise | 990 € |

## À quoi ça sert

Suivre et plafonner la dépense.

> [!WARNING]
> Un budget **alerte**, il n'arrête pas les ressources.

## Piloter

- **CLI** : `scw billing` (`budget`, `budget-alert`, factures).
- **Terraform** : `scaleway_billing_budget`, `..._budget_alert`, `..._budget_alert_notification`.
- **API** : Billing.

## Venant de GCP

Pas d'export continu de la facturation vers un entrepôt : passer par l'API.

## Alternatives en logiciel libre

- **OpenCost** : coûts Kubernetes (Apache 2.0).
- **Infracost** : estimation depuis Terraform (Apache 2.0).
