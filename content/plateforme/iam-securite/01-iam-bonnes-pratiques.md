---
title: IAM, les bonnes pratiques
docs:
  Understanding IAM Policies: https://www.scaleway.com/en/docs/iam/policies-permissions/policy/
  Request-level conditions: https://www.scaleway.com/en/docs/iam/policies-permissions/understanding-request-level-conditions/
  How to enforce Multifactor Authentication for an Organization: https://www.scaleway.com/en/docs/iam/security/enforce-mfa/
  How to set and manage credential maximum duration: https://www.scaleway.com/en/docs/iam/credentials/set-credentials-maximum-duration/
---

Les objets sont décrits dans la fiche [IAM](#iam). Une **policy** donne des *permission sets* à **un** principal (groupe,
utilisateur ou application), sur un Project ou l'Organization, éventuellement sous condition.

## Personnes

- **MFA** imposée à l'Organization.
- **SAML** vers l'annuaire et **SCIM** pour les arrivées et départs.
- Droits donnés à des **groupes**, pas à des personnes.
- Le compte Owner ne sert pas au quotidien.

## Une matrice simple

| Groupe | dev | prod |
|---|---|---|
| Développeurs | accès complet aux produits utilisés | lecture |
| Exploitation | accès complet | accès complet |
| Finance | facturation en lecture | facturation en lecture |

## Programmes

Une **application** par service, clé à expiration : voir [Authentifier un appel](#authentification).

## Conditions

Les conditions s'écrivent en **CEL** :

| Condition | Effet |
|---|---|
| `cidr('203.0.113.0/24').containsIP(request.ip)` | depuis une plage d'adresses |
| `resource.name.startsWith("staging") && resource.locality.startsWith("fr-par")` | ressources nommées, à Paris |

`resource.name`, `resource.id` et `resource.locality` ne sont pris en compte que par certains produits (Secret Manager,
par exemple) : vérifier avant de s'y fier.

## Garde-fous

- Règles de **refus** pour interdire la suppression en production.
- Protection contre la suppression des secrets et des ressources qui la proposent.
- Groupes, applications et policies décrits en [Terraform](#terraform).

## Revoir

Chaque trimestre : comptes inactifs, clés sans expiration, `FullAccess` au niveau Organization. Suivre les changements
dans [Audit Trail](#audit-trail).
