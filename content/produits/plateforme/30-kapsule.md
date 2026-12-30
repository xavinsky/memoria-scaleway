---
title: Kubernetes Kapsule
subgroup: Conteneurs
statut: GA
gcp: GKE (Standard)
docs:
  Page produit: https://www.scaleway.com/en/kubernetes-kapsule/
  Documentation: https://www.scaleway.com/en/docs/kubernetes/
  Offres de control plane: https://www.scaleway.com/en/docs/kubernetes/service-definition/kubernetes-control-plane-offers/
  Politique de versions: https://www.scaleway.com/en/docs/kubernetes/setup-lifecycle/version-support-policy/
  Kapsule ou Kosmos: https://www.scaleway.com/en/docs/kubernetes/concepts/understanding-differences-kapsule-kosmos/
  API: https://www.scaleway.com/en/developers/api/kubernetes
---

## Ce que c'est

Kubernetes managé : Scaleway exploite le *control plane*, les **pools** de nœuds sont des [Instances](#instances) x86, ARM ou GPU. Mono ou multi-zone dans une région.

| Control plane | Mémoire | SLA | Nœuds au plus | Prix HT |
|---|---|---|---|---|
| Mutualisé | jusqu'à 4 Go | aucun | 150 | **gratuit** |
| Dedicated 4 | 4 Go | 99,5 % | 250 | 0,11 €/h |
| Dedicated 8 | 8 Go | 99,5 % | 500 | 0,18 €/h |
| Dedicated 16 | 16 Go | 99,5 % | 500 | 0,35 €/h |

Les offres dédiées ont deux répliques de l'API server, des **journaux d'audit** et un etcd de 200 Mo (55 Mo en mutualisé) ; elles engagent pour 30 jours. etcd est répliqué sur plusieurs zones dans toutes les offres. Les nœuds et les volumes se paient en plus.

### Fonctions

- CNI **Cilium** ou **Calico** ; isolation contrôlée ou totale dans un [Private Network](#vpc) ; liste d'IP autorisées sur l'API.
- **Autoscaling** et **autoheal** des pools ; *user data* (cloud-init) par pool ; security groups au choix.
- Volumes persistants sur [Block Storage](#block-storage) et [File Storage](#file-storage).
- Services `LoadBalancer` créant un [Load Balancer](#load-balancer).
- Pilote NVIDIA préinstallé sur les nœuds GPU, GPU Operator, MIG et *time-slicing*.
- Métriques et journaux dans [Cockpit](#cockpit).

### Versions

Nouvelles versions mineures disponibles quelques semaines ou jours après la sortie amont (1.37 en août 2026), maintenues au moins 12 mois. En fin de support, le cluster est **mis à niveau d'office**. Mise à jour automatique des correctifs en option, effectuée en place (le nœud garde nom, adresses et stockage local).

> [!WARNING]
> À partir du 28 février 2027, les étiquettes (*tags*) d'un pool ne définissent plus de *labels* ni de *taints* : utiliser les champs `labels` et `taints`.

### Quotas

20 clusters, 40 après vérification de l'identité ; 1 cluster à control plane dédié, 4 ensuite.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Microservices, plateformes internes, outils de données et d'IA auto-hébergés (Airflow, MLflow, vLLM).

**À éviter** pour quelques conteneurs HTTP sans état ([Serverless Containers](#serverless-containers)). Il faut savoir exploiter Kubernetes : seul le *control plane* est managé.

## Piloter

- **CLI** : `scw k8s` (`cluster`, `pool`, `node`, `kubeconfig install`, `version list`).
- **Terraform** : `scaleway_k8s_cluster`, `scaleway_k8s_pool`, `scaleway_k8s_acl`.
- **API** : Kubernetes, régionale.

```bash
scw k8s cluster create name=demo version=1.37.0 cni=cilium pools.0.name=default pools.0.node-type=PRO2-S pools.0.size=3
scw k8s kubeconfig install CLUSTER_ID
```

## Venant de GCP

- Correspond à **GKE Standard**. Pas d'équivalent d'**Autopilot**.
- Pas de *Workload Identity* comparable : les pods s'authentifient avec des clés d'API, à conserver dans [Secret Manager](#secret-manager) (voir External Secrets).
- Pas de *release channels* : choix d'une version et mise à jour des correctifs.
- Le control plane mutualisé gratuit n'a pas d'équivalent aussi large chez Google.

## Alternatives en logiciel libre

- **Kubernetes** installé avec **kubeadm**, **k3s** ou **Talos**.
- **Cluster API** : gestion déclarative de clusters.
