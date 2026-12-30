---
title: Plateforme et DevOps hors catalogue
---

Services de plateforme sans produit Scaleway, avec le contournement à partir de l'existant.

| Absent | Équivalent GCP | Contournement |
|---|---|---|
| Authentification des utilisateurs d'une application | Identity Platform | Keycloak, authentik ou annuaire d'entreprise en OpenID Connect |
| Fédération d'identité de charge de travail (OIDC) | Workload Identity Federation | clé d'API encadrée, voir [Authentifier la chaîne](#authentifier-la-chaine) |
| Bus d'événements des produits | Eventarc | déclencheurs HTTP, CRON, [Queues](#queues) et [NATS](#nats) |
| Dossiers dans la hiérarchie | Folders | préfixes de noms et annotations, voir [Organization et Projects](#hierarchie) |
| Posture de sécurité | Security Command Center | **Prowler**, **Checkov** (couverture de Scaleway à vérifier) |
| Détection sur hôtes et clusters, IDS | Cloud IDS | **Wazuh**, **Falco** |
| Détection de données sensibles (DLP) | Sensitive Data Protection | **Presidio** |
| Périmètre de services | VPC Service Controls | aucun contournement équivalent |

Les événements de compte se suivent dans [Audit Trail](#audit-trail), avec des alertes.

## Alternatives en logiciel libre

- **Keycloak** (Apache 2.0) : identité des utilisateurs.
- **Prowler**, **Checkov** (Apache 2.0), **Falco** (Apache 2.0), **Wazuh** (GPL), **Presidio** (MIT).
