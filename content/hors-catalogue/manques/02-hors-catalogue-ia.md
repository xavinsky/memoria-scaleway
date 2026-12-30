---
title: IA hors catalogue
docs:
  How to use function calling: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/use-function-calling/
  Containers limitations: https://www.scaleway.com/en/docs/serverless-containers/concepts/containers-limitations/
  Jobs limitations: https://www.scaleway.com/en/docs/serverless-jobs/concepts/jobs-limitations/
  Using Embeddings API: https://www.scaleway.com/en/docs/generative-apis/api-cli/using-embeddings-api/
  Generative APIs supported models: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/supported-models/
  PostgreSQL extensions reference: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/postgresql-extensions/
  Choosing the right GPU Instance type: https://www.scaleway.com/en/docs/gpu/reference-content/choosing-gpu-instance-type/
  How to use scratch storage on H100 and L40S and L40S GPU Instances: https://www.scaleway.com/en/docs/gpu/how-to/use-scratch-storage-h100-instances/
  Scaleway account - Organization quotas: https://www.scaleway.com/en/docs/organizations-and-projects/organization/organization-quotas/
  Scaleway Docker AI images: https://www.scaleway.com/en/docs/gpu/reference-content/docker-images/
  Jobs - Quickstart: https://www.scaleway.com/en/docs/serverless-jobs/quickstart/
  How to send metrics and logs to your Cockpit: https://www.scaleway.com/en/docs/cockpit/how-to/send-metrics-logs-to-cockpit/
  CLI scw mcp: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/mcp.md
---

Services d'IA sans produit Scaleway, avec le contournement à partir de l'existant. Les modèles eux-mêmes sont servis
par les [Generative APIs](#generative-apis).

| Absent | Équivalent GCP | Contournement |
|---|---|---|
| RAG managé | Agent Search | [PostgreSQL](#postgresql-mysql) `pgvector` et Generative APIs |
| Service d'agents | services d'agents managés | l'agent est votre application |
| Entraînement managé | entraînement Vertex AI | [Instances GPU](#gpu-instances) |
| Plateforme MLOps | Vertex AI | MLflow sur les briques existantes |
| Filtre de contenu managé | Model Armor | modèle de modération, règles applicatives |

## RAG

```
indexation : Object Storage ─> job : extraction, découpage ─> embeddings ─> PostgreSQL (pgvector)
question   : embedding ─> recherche ─> reclassement ─> modèle ─> réponse citée
```

| Étape | Choix |
|---|---|
| Documents | [Object Storage](#object-storage) |
| Extraction | bibliothèque Python, ou modèle OCR des Generative APIs pour les scans |
| Indexation | [Serverless Job](#serverless-jobs) planifié |
| Embeddings | `qwen3-embedding-8b` (dimension au choix) ou `bge-multilingual-gemma2` (3 584) |
| Base | PostgreSQL avec `pgvector`, ou [OpenSearch](#opensearch) |
| Reclassement | `POST /v1/rerank` |
| Réponse | modèle de conversation, API en [Serverless Container](#serverless-containers) |

`pgvector` indexe en HNSW jusqu'à 2 000 dimensions sur le type `vector` et 4 000 sur `halfvec` : demander 1 024
dimensions à `qwen3-embedding-8b`, ou stocker `bge-multilingual-gemma2` en `halfvec(3584)`.

## Agents

- Le modèle choisit les outils par le *function calling* des Generative APIs ; la boucle est dans votre code.
- Exécution en Serverless Container ou sur [Kapsule](#kapsule). État dans PostgreSQL, sessions dans [Redis](#redis).
- Serveur MCP : à héberger de la même façon, privé et authentifié. `scw mcp` pilote Scaleway depuis un assistant.
- Tâches longues : [Queues](#queues), puis un job.

## Entraînement et affinage

| Travail | Moyen |
|---|---|
| Affinage LoRA ou QLoRA jusqu'à une quinzaine de milliards de paramètres | une Instance GPU L40S ou H100 |
| Affinage d'un modèle de 70 milliards | plusieurs H100 (SXM) |
| Entraînement distribué à grande échelle | [GPU Clusters](#gpu-clusters), Slurm |

- Données et points de reprise dans l'Object Storage. Le *scratch storage* est effacé à l'arrêt.
- Un GPU L4 ou L40S demande la vérification de l'identité ; les H100 et plusieurs GPU se demandent au support.
  Vérifier aussi le stock dans la zone.
- Une Instance GPU oubliée reste facturée : arrêt automatique en fin de script.
- Modèle servi par un [Dedicated Deployment](#generative-apis-dedicated) (import Hugging Face en bêta, architectures
  prises en charge seulement) ou par vLLM sur Instance ou Kapsule.

## MLOps

| Fonction | Choix |
|---|---|
| Suivi des essais, registre | **MLflow** : base PostgreSQL, artefacts dans l'Object Storage |
| Pipelines | [Data Orchestrator](#data-orchestrator), Airflow ou Kubeflow sur Kapsule |
| Calcul | Jobs (processeur), Instances GPU |
| Service | FastAPI en Serverless Container ; KServe sur Kapsule |
| Surveillance | [Cockpit](#cockpit), mesures de dérive dans un job (**Evidently**) |

MLflow atteint l'Object Storage avec `MLFLOW_S3_ENDPOINT_URL=https://s3.fr-par.scw.cloud`. Son interface reste en
accès privé ou derrière un fournisseur d'identité.

## Filtrage de contenu

Ajouter un modèle de modération ou des règles applicatives. Le WAF d'[Edge Services](#edge-services) ne protège pas
contre l'injection de consignes. Voir [Évaluation, sécurité et conformité](#evaluation-securite-conformite).

## Alternatives en logiciel libre

- **LlamaIndex** (MIT), **LangChain** (MIT), **Haystack** (Apache 2.0), **Qdrant** (Apache 2.0), **Docling** (MIT).
- **LangGraph** (MIT), **Pydantic AI** (MIT), **Langfuse** (cœur MIT).
- **PyTorch**, **transformers**, **peft**, **TRL**, **Axolotl** (Apache 2.0).
- **MLflow**, **Kubeflow**, **KServe**, **Feast**, **Evidently** (Apache 2.0).
