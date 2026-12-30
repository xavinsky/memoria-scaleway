---
title: Choisir le calcul
docs:
  Choosing the best Scaleway Instance type for your workload: https://www.scaleway.com/en/docs/instances/reference-content/choosing-instance-type/
  Differences between Serverless Jobs, Containers and Functions: https://www.scaleway.com/en/docs/serverless-containers/concepts/difference-jobs-functions-containers/
  Understanding differences between the Kapsule and Kosmos managed Kubernetes services: https://www.scaleway.com/en/docs/kubernetes/concepts/understanding-differences-kapsule-kosmos/
---

| Besoin | Choix |
|---|---|
| API ou site en conteneur, trafic variable | [Serverless Containers](#serverless-containers) |
| Petit traitement déclenché | [Serverless Functions](#serverless-functions) |
| Traitement par lots planifié | [Serverless Jobs](#serverless-jobs) |
| Nombreux services, besoins Kubernetes | [Kapsule](#kapsule) |
| Contrôle du système | [Instances](#instances) |
| Performance stable, virtualisation, licences liées au matériel | [Elastic Metal](#elastic-metal) |
| Modèles d'IA | [Generative APIs](#generative-apis), sinon [GPU](#gpu-instances) |
| Build macOS et iOS | [Apple silicon](#apple-silicon) |

## Ordre des questions

1. Un **service managé** fait-il déjà le travail ?
2. Le programme est-il **sans état** et en conteneur ? Serverless.
3. Faut-il des *DaemonSets*, des volumes, un réseau fin ? Kapsule.
4. Sinon, Instance.

La charge continue et régulière coûte moins cher sur une Instance ou un nœud que sur le serverless.
