---
title: IAM
subgroup: Sécurité et identité
statut: GA
gcp: Cloud IAM
docs:
  Documentation: https://www.scaleway.com/en/docs/iam/
  Concepts: https://www.scaleway.com/en/docs/iam/concepts/
  FAQ: https://www.scaleway.com/en/docs/iam/faq/
  Conditions sur les ressources: https://www.scaleway.com/en/docs/iam/policies-permissions/understanding-resource-level-conditions/
  API: https://www.scaleway.com/en/developers/api/iam
---

## Ce que c'est

Gestion des identités et des droits d'une [Organization](#organisations-projets). Gratuit.

- **Principals** : *users* (Owner, Members), *groups*, *applications* (identités non humaines). Groupes gérés *All Users* et *All Applications*.
- **Clé d'API** : un *access key* (identifiant) et un *secret key*, portée par un utilisateur ou une application.
- **Policy** : des règles composées de **permission sets** (`InstancesFullAccess`), d'une **portée** (Project ou Organization) et de **conditions** en langage **CEL** (adresse IP, date, *user agent*, et sur certains produits nom, identifiant ou lieu de la ressource). Une policy vise un seul principal.
- **Règles de refus** (*deny*).
- **SAML** pour la connexion, **SCIM** pour le provisionnement, MFA imposable.
- Clés SSH, types post-quantiques compris ; `ssh-dss` n'est plus accepté.

### Quotas

| Objet | Limite par Organization |
|---|---|
| Utilisateurs | 50 |
| Groupes | 50 |
| Applications | 100 |
| Clés d'API | 100 |
| Policies | 50 |

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Une application par service, avec sa clé et les seuls droits nécessaires sur son Project.

> [!WARNING]
> Ne pas utiliser la clé personnelle de l'Owner dans un programme : créer une application IAM, limiter la portée et donner une date d'expiration.

## Piloter

- **CLI** : `scw iam` (`application`, `api-key`, `group`, `policy`, `user`).
- **Terraform** : `scaleway_iam_application`, `scaleway_iam_api_key`, `scaleway_iam_group`, `scaleway_iam_policy`, `scaleway_iam_saml`, `scaleway_iam_scim`.
- **API** : IAM, globale. L'en-tête d'authentification est `X-Auth-Token: <secret key>`.

## Venant de GCP

- Une **application** tient le rôle d'un *service account*, mais s'authentifie par clé : pas de compte attaché à la ressource ni de *Workload Identity Federation*.
- Les **permission sets** sont prédéfinis : pas de rôles personnalisés permission par permission.
- La hiérarchie n'a que deux niveaux, sans dossiers.

## Alternatives en logiciel libre

- **Keycloak** : fournisseur d'identité (Apache 2.0).
- **authentik** : identité et SSO (cœur sous licence MIT).
- **OpenFGA** : autorisation fine (Apache 2.0).
