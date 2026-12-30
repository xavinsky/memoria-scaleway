---
title: Generative APIs, Dedicated Deployment
subgroup: Modèles
aka: Managed Inference
statut: GA
gcp: Vertex AI endpoints
docs:
  Documentation: https://www.scaleway.com/en/docs/generative-apis/
  Créer un déploiement: https://www.scaleway.com/en/docs/generative-apis/deployments/create-deployment/
  Importer un modèle: https://www.scaleway.com/en/docs/generative-apis/deployments/import-custom-model/
  Autoscaling: https://www.scaleway.com/en/docs/generative-apis/deployments/configure-autoscaling/
  API: https://www.scaleway.com/en/developers/api/managed-inference
---

## Ce que c'est

Un modèle déployé sur des **GPU réservés** au client, avec un point d'accès compatible OpenAI. Scaleway exploite le serveur d'inférence.

- Modèles proposés par la console, ou **import depuis Hugging Face** (modèles restreints compris, avec un jeton). L'import depuis Object Storage est annoncé.
- Point d'accès public avec IP autorisées, ou **Private Network**.
- Nombre de répliques réglable, métriques dans [Cockpit](#cockpit).

| Nœud | Prix HT par heure (converti) |
|---|---|
| L4 | 0,93 € |
| L40S | 1,72 € |
| H100 | 3,40 € |
| H100-2 | 6,68 € |
| H100-SXM-2 / 4 / 8 | 7,95 € / 15,22 € / 30,06 € |

Stockage d'un modèle importé en plus.

## À quoi ça sert

Volume soutenu, modèle affiné ou absent du catalogue, exigence d'isolement réseau.

**À éviter** pour un trafic faible ou irrégulier : [Generative APIs](#generative-apis) au jeton coûte bien moins.

## Piloter

- **CLI** : `scw inference` (`model`, `node-type`, `deployment`, `endpoint`).
- **Terraform** : `scaleway_inference_deployment`, `scaleway_inference_model`.
- **API** : Managed Inference (nom conservé), régionale.

> [!WARNING]
> Un déploiement est facturé tant qu'il existe.

## Venant de GCP

Correspond au déploiement d'un modèle sur un *endpoint* Vertex AI. Pas de répartition de trafic entre versions ni de prédiction par lot sur endpoint dédié.

## Alternatives en logiciel libre

- **vLLM** sur [GPU Instances](#gpu-instances) ou [Kapsule](#kapsule).
- **KServe** : service de modèles sur Kubernetes (Apache 2.0).
