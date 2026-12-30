---
title: Memoria Scaleway
---

Memoria Scaleway est un aide-mémoire en français sur **la data, le DevOps et l'IA avec les produits Scaleway** :
ce que fait chaque service, quand le choisir, quand l'éviter, comment le piloter, avec les liens vers la
documentation officielle. Le site est non officiel, sans lien avec Scaleway.

## Scaleway en bref

Fournisseur de cloud européen du groupe iliad. Les ressources vivent dans des **régions** (Paris `fr-par`,
Amsterdam `nl-ams`, Varsovie `pl-waw`, Milan `it-mil`), découpées en **zones** ; la disponibilité varie d'un produit
à l'autre. Une [Organization](#organisations-projets) porte la facturation et les droits, des Projects groupent les
ressources.

## Ce que contient le site

| Onglet | Ce qu'on y trouve | Pour commencer |
|---|---|---|
| Architectures Data | Choix du stockage, modélisation, ingestion, streaming, lakehouse, orchestration | [Choisir une base](#choisir-une-base) |
| Architectures IA | Service de modèles, appels en production, conformité, application de référence | [Choisir un mode de service](#choisir-un-mode) |
| DevOps | CI/CD, déploiement, Infrastructure as Code, observabilité, poste | [La chaîne CI/CD](#chaine-cicd) |
| APIs et SDK | Conventions de l'API, authentification, SDK, appels par service | [L'API Scaleway](#api-rest) |
| Plateforme | Hiérarchie, régions, réseau, IAM, coûts, quotas, support | [Organization et Projects](#hierarchie) |
| Syntaxes | Aide-mémoire du CLI, de Terraform et du SQL ClickHouse | [scw, les bases](#scw-bases) |
| Hors catalogue | Ce que Scaleway ne propose pas, et comment faire avec l'existant | [Data](#hors-catalogue-data), [IA](#hors-catalogue-ia), [plateforme](#hors-catalogue-plateforme) |
| LexiquIA | Les termes propres à Scaleway | [LexiquIA](#lexique) |
| Produits | Une fiche par service | [Instances](#instances), [Object Storage](#object-storage), [IAM](#iam) |

## Par où commencer

- **Exécuter une application** : [Serverless Containers](#serverless-containers), puis [Kapsule](#kapsule) ou les
  [Instances](#instances) selon le besoin de contrôle.
- **Stocker des données** : [PostgreSQL et MySQL](#postgresql-mysql), [Object Storage](#object-storage).
- **Traiter des données** : [Serverless Jobs](#serverless-jobs), [Data Orchestrator](#data-orchestrator),
  [Data Warehouse](#data-warehouse), [Kafka](#kafka), [Spark](#spark).
- **Appeler un modèle d'IA** : [Generative APIs](#generative-apis).
- **Livrer** : [Container Registry](#container-registry), [Terraform](#terraform), [CLI](#cli-scw).
- **Sécuriser et exploiter** : [IAM](#iam), [Secret Manager](#secret-manager), [Cockpit](#cockpit),
  [facturation](#facturation).

## Venant de Google Cloud

| Google Cloud | Scaleway |
|---|---|
| Compute Engine | [Instances](#instances) |
| GKE | [Kubernetes Kapsule](#kapsule) |
| Cloud Run, Cloud Run functions | [Serverless Containers](#serverless-containers), [Functions](#serverless-functions) |
| Cloud Storage | [Object Storage](#object-storage) |
| Cloud SQL | [PostgreSQL et MySQL](#postgresql-mysql), [Serverless SQL](#serverless-sql) |
| BigQuery | [Data Warehouse](#data-warehouse), sans équivalent complet |
| Pub/Sub | [Queues](#queues), [Topics and Events](#topics-and-events), [NATS](#nats) |
| Cloud Composer | [Data Orchestrator](#data-orchestrator) |
| Vertex AI | [Generative APIs](#generative-apis), [Dedicated Deployment](#generative-apis-dedicated) |

Les différences qui comptent le plus : pas de ressources **globales** (VPC, répartiteur de charge), une hiérarchie à
deux niveaux sans dossiers, et des identités de programme par **clé d'API** sans compte attaché aux ressources.
