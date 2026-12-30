---
title: Data Orchestrator
subgroup: Analytique
statut: bêta publique
gcp: Workflows, Managed Service for Apache Airflow
docs:
  Page produit: https://www.scaleway.com/en/data-orchestrator/
  Documentation: https://www.scaleway.com/en/docs/data-orchestrator/
  Concepts: https://www.scaleway.com/en/docs/data-orchestrator/concepts/
  Tâches d'action: https://www.scaleway.com/en/docs/data-orchestrator/reference-content/action-tasks/
  Référence du DSL: https://www.scaleway.com/en/docs/data-orchestrator/reference-content/dsl-reference/
  API: https://www.scaleway.com/en/developers/api/data-orchestrator
---

## Ce que c'est

Orchestrateur de **workflows** managé, décrit en YAML selon l'**Open Workflow Specification** (DSL 1.0.3) ou composé dans une vue graphique. Région Paris.

- **Tâches d'action** : Serverless Jobs, Functions et Containers, appel HTTP, opérations Object Storage, Generative APIs (chat, embeddings, reranking, transcription), affectation de variables, levée d'erreur, attente.
- **Tâches logiques** : `switch`, `fork` (branches parallèles), `for`, `try-catch` avec reprises.
- **Déclenchement** : manuel ou planifié (cron).
- **Suivi** : chaque exécution conserve l'état et les journaux de ses tâches ; elle peut être mise en pause, reprise ou arrêtée.
- **Limites de la bêta** : pas de déclencheur sur événement, pas de tâche Spark, et la vue graphique ne compose que des Serverless Jobs et des liaisons simples.

Le catalogue public ne contient pas de tarif pour ce produit.

## À quoi ça sert

- Enchaîner des traitements serverless : ingestion, transformation, chargement.
- Pipelines courts d'IA : lire un fichier, appeler un modèle, écrire le résultat.

**À éviter** pour un pipeline critique tant que le produit est en bêta, ou quand il faut des centaines de connecteurs, du *backfill* et des dépendances entre DAG : déployer Apache Airflow. Pour lancer un seul traitement à heure fixe, le cron d'un [Serverless Job](#serverless-jobs) suffit.

## Piloter

- **CLI** : `scw workflows definition` (`create`, `start`, `update`), `scw workflows run` (`list`, `pause`, `resume`, `terminate`).
- **Terraform** : `scaleway_dataorchestrator_workflow`.
- **API** : Data Orchestrator (version alpha). Un SDK TypeScript est publié (`data-orchestrator-sdk-typescript`).

```yaml
document:
  dsl: 1.0.3
  namespace: data
  name: ingestion-quotidienne
  version: 1.0.0
do:
  - ingerer:
      call: serverless_job
      with:
        id: "SERVERLESS_JOB_ID"
        region: "fr-par"
```

Le workflow et le job appelé sont dans le même projet. Le schéma JSON du DSL est publié pour valider les fichiers.

## Venant de GCP

- Par la forme (YAML déclaratif, appels de services), il ressemble à **Workflows**.
- Par l'usage visé (pipelines de données), il occupe la place de **Managed Service for Apache Airflow**, sans les DAG en Python ni l'écosystème d'opérateurs.

## Alternatives en logiciel libre

- **Apache Airflow** : la référence des DAG en Python.
- **Dagster** : orchestration centrée sur les jeux de données ; un adaptateur `dagster-scaleway` existe.
- **Prefect**, **Kestra** : orchestrateurs légers, Kestra en YAML.
- **Argo Workflows** : workflows natifs Kubernetes.
