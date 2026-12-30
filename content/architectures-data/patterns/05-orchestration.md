---
title: Orchestration
docs:
  Data Orchestrator - Concepts: https://www.scaleway.com/en/docs/data-orchestrator/concepts/
  Data Orchestrator DSL reference (based on Open Workflow Specification): https://www.scaleway.com/en/docs/data-orchestrator/reference-content/dsl-reference/
  Monitor a workflow using Data Orchestrator: https://www.scaleway.com/en/docs/data-orchestrator/how-to/monitor-workflow/
  Schedule a Serverless Job using triggers: https://www.scaleway.com/en/docs/serverless-jobs/execution-and-scheduling/manage-job-triggers/
---

L'orchestrateur décide **quoi lancer, quand et dans quel ordre**. Il ne calcule pas : le travail reste dans des jobs,
des fonctions, Spark ou l'entrepôt.

## Trois niveaux

| Niveau | Outil | Ce qu'il apporte | Ce qu'il n'a pas |
|---|---|---|---|
| Planification | CRON d'un [Job](#serverless-jobs) | rien à héberger, reprises | enchaînement |
| Workflow | [Data Orchestrator](#data-orchestrator) | YAML, branches, boucles, `try-catch`, historique | déclenchement sur événement, tâche Spark, DAG en Python |
| Plateforme | **Airflow**, **Dagster** sur [Kapsule](#kapsule) | dépendances riches, *backfills*, connecteurs | rien de managé : base, mises à jour et sécurité à charge |

Commencer au niveau le plus bas qui suffit. Data Orchestrator est en bêta : garder les traitements dans des jobs
autonomes, pour pouvoir changer d'orchestrateur sans les réécrire.

## Héberger Airflow

```
Kapsule : scheduler, webserver, exécuteur Kubernetes (un pod par tâche)
PostgreSQL managé : métadonnées
Object Storage : journaux des tâches
Secret Manager + External Secrets : connexions
```

- Chart Helm officiel, DAG livrés par image ou synchronisation git.
- Un pool de nœuds qui descend à zéro pour les tâches.
- L'interface derrière un accès privé ou un fournisseur d'identité : elle permet d'exécuter du code.

## Écrire des tâches sûres

1. **Idempotentes** : relancer ne double rien.
2. **Paramétrées par date logique**, jamais par l'heure courante.
3. **Courtes et reprenables** : découper plutôt qu'une tâche de dix heures.
4. **Sorties atomiques** : écrire à part, puis publier.
5. **Reprises** avec délai croissant, et un nombre borné.

## Déclencher sur événement

Ni l'Object Storage ni les bases ne publient d'événements vers une file de façon disponible pour tous. Deux montages :
le producteur envoie un message ([Queues](#queues), [NATS](#nats)) qui déclenche une
[fonction](#serverless-functions), ou un job planifié balaie un préfixe et traite ce qui est nouveau.

## Surveiller

Alerter sur l'**échec**, mais aussi sur l'**absence** : un traitement qui n'a pas tourné ne produit aucune erreur.
Vérifier la fraîcheur des tables produites.

## Alternatives en logiciel libre

- **Apache Airflow**, **Dagster**, **Prefect**, **Kestra**, **Argo Workflows** (Apache 2.0).
