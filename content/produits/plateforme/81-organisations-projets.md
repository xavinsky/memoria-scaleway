---
title: Organizations et Projects
subgroup: Sécurité et identité
statut: GA
gcp: Organization et projets
docs:
  Documentation: https://www.scaleway.com/en/docs/organizations-and-projects/
  Comprendre: https://www.scaleway.com/en/docs/organizations-and-projects/concepts/understanding-organization-project/
  API: https://www.scaleway.com/en/developers/api/account
---

## Ce que c'est

- L'**Organization** est créée avec le compte ; elle porte la facturation, IAM et les quotas.
- Les **Projects** groupent les ressources. Ils sont **multi-régions** ; un Project par défaut existe.

Les **quotas** s'appliquent par Organization et par produit ; ils sont plus bas avant la vérification du compte. MFA imposable à tous les membres.

### Quotas

**25 Projects** au plus par Organization : en tenir compte dans le découpage.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Séparer les environnements et les équipes, limiter les droits et lire la facture par Project.

## Piloter

- **CLI** : `scw account project` (`create`, `list`, `list-resources`, `delete-with-resources`).
- **Terraform** : `scaleway_account_project`.
- **API** : Account.

> [!WARNING]
> `delete-with-resources` détruit le Project et tout ce qu'il contient.

## Venant de GCP

Deux niveaux seulement : pas de **dossiers** ni de politiques d'organisation héritées. L'identifiant d'un Project est un UUID.

## Alternatives en logiciel libre

Sans objet : il s'agit de la structure du compte.
