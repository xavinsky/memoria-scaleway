---
title: Application de référence
docs:
  Using Generative APIs: https://www.scaleway.com/en/docs/generative-apis/api-cli/using-generative-apis/
  How to deploy a container: https://www.scaleway.com/en/docs/serverless-containers/deployment/deploy-container/
  Managed Database for PostgreSQL and MySQL - Quickstart: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/quickstart/
---

Un assistant qui répond aux salariés à partir des documents internes.

```
navigateur ─> Edge Services (WAF) ─> API (Serverless Container)
                                        ├─> fournisseur d'identité (connexion)
                                        ├─> PostgreSQL + pgvector (passages, conversations)
                                        └─> Generative APIs (embeddings, reclassement, réponse)
documents ─> Object Storage ─> Job planifié (extraction, découpage, embeddings) ─> PostgreSQL
```

| Couche | Services |
|---|---|
| Exécution | [Serverless Containers](#serverless-containers), [Jobs](#serverless-jobs) |
| Modèles | [Generative APIs](#generative-apis) |
| Données | [Object Storage](#object-storage), [PostgreSQL](#postgresql-mysql) sur [Private Network](#vpc) |
| Identité | une application [IAM](#iam) par composant ; [Secret Manager](#secret-manager) |
| Exploitation | [Cockpit](#cockpit), [budgets](#facturation) |
| Livraison | [Terraform](#terraform), [Container Registry](#container-registry), CI |

L'authentification des **utilisateurs** n'est fournie par aucun service Scaleway : Keycloak, authentik ou l'annuaire de
l'entreprise en OpenID Connect.

## Ordre de construction

1. Terraform : Project, réseau, base, buckets, applications IAM.
2. Job d'indexation sur un petit corpus ; vérifier la recherche seule.
3. API avec réponse citée ; jeu d'évaluation.
4. Connexion des utilisateurs et filtrage par groupe.
5. CI, alertes, budgets, sauvegardes essayées.

## Ce qui coûte

| Poste | Ordre de grandeur mensuel hors taxes |
|---|---|
| PostgreSQL `DB-POP2-2C-8G` | environ 105 €, plus le stockage |
| Jetons : 1 000 questions par jour, 4 000 en entrée et 500 en sortie, `mistral-small-3.2` | environ 23 € |
| Conteneur et jobs | faible, une part souvent couverte par le gratuit |
| Stockage objet | environ 16 € par To |

La base coûte plus que le modèle à ce volume. Pour un essai, [Serverless SQL](#serverless-sql) réduit ce poste.

## Voir aussi

[RAG](#hors-catalogue-ia), [Appeler un modèle](#appeler-un-modele),
[Évaluation, sécurité et conformité](#evaluation-securite-conformite).
