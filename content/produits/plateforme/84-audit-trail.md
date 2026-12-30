---
title: Audit Trail
subgroup: Sécurité et identité
statut: GA
gcp: Cloud Audit Logs
docs:
  Documentation: https://www.scaleway.com/en/docs/audit-trail/
  FAQ: https://www.scaleway.com/en/docs/audit-trail/faq/
  API: https://www.scaleway.com/en/developers/api/audit-trail
---

## Ce que c'est

Journal des actions effectuées dans l'Organization, réussies ou non : qui, quand, depuis quelle adresse, par quelle méthode d'API.

- Événements stockés dans la région de l'activité ; produits globaux (IAM) à Paris.
- Couverture étendue produit par produit.
- **Export** vers [Object Storage](#object-storage), intégration Splunk.
- **Alertes** préconfigurées et personnalisées (payantes, les personnalisées même désactivées).

Gratuit hors alertes et stockage des exports.

## À quoi ça sert

Enquêtes de sécurité et conformité.

> [!TIP]
> Mettre en place l'export vers un bucket dès le départ pour conserver les événements au-delà de la rétention de la console.

## Piloter

- **CLI** : `scw audit-trail event list`, `product list`.
- **Terraform** : `scaleway_audit_trail_trail` (export).
- **API** : Audit Trail, régionale.

## Venant de GCP

Correspond aux journaux d'activité d'administration. Vérifier pour chaque produit si les accès aux données sont tracés.

## Alternatives en logiciel libre

- **Wazuh** (GPL, AGPL) : collecte et analyse de journaux de sécurité.
