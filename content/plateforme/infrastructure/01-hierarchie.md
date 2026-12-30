---
title: Organization et Projects
docs:
  Organizations and Projects - Concepts: https://www.scaleway.com/en/docs/organizations-and-projects/concepts/
  How to create a Scaleway Project: https://www.scaleway.com/en/docs/organizations-and-projects/project/create-a-project/
  Terraform scaleway_account_project: https://github.com/scaleway/terraform-provider-scaleway/blob/main/docs/resources/account_project.md
---

La hiérarchie a **deux niveaux** : une [Organization](#organisations-projets), puis des **Projects**. Ni dossiers, ni
politiques héritées : tout se règle à l'un de ces deux niveaux.

| Porté par l'Organization | Porté par le Project |
|---|---|
| facturation et budgets | ressources |
| membres, groupes, applications IAM | portée des droits |
| quotas | détail des coûts |
| SAML, SCIM, MFA | clés SSH, réseaux |

## Découper

```
Organization « boutique »
├── socle            DNS, registre, état Terraform
├── boutique-dev
├── boutique-prod
└── data-prod
```

- Un Project par **application et environnement** ; la production toujours à part.
- Les ressources partagées dans un Project `socle`, avec des droits donnés explicitement aux autres.
- Rien dans le Project `default`.
- **25 Projects** au plus par Organization par défaut : avec beaucoup d'applications, regrouper par domaine ou demander
  un relèvement.
- Des [annotations](#annotations) pour ce que le découpage ne dit pas : équipe, centre de coût.

## Créer un Project en code

```hcl
resource "scaleway_account_project" "prod" {
  name = "boutique-prod"
}
```

## Plusieurs Organizations

Pour des entités juridiques ou des factures réellement séparées. Droits, quotas et réseaux ne se partagent pas.

## Depuis GCP

| GCP | Scaleway |
|---|---|
| Organization | Organization |
| Dossier | aucun équivalent : préfixes de noms et annotations |
| Projet | Project (identifiant UUID, nom modifiable) |
| Organization Policy | règles de refus IAM, plus limitées |
