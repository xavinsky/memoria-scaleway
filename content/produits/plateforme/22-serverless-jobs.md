---
title: Serverless Jobs
subgroup: Serverless
statut: GA
gcp: Cloud Run jobs
docs:
  Page produit: https://www.scaleway.com/en/serverless-jobs/
  Documentation: https://www.scaleway.com/en/docs/serverless-jobs/
  Comprendre les jobs: https://www.scaleway.com/en/docs/serverless-jobs/concepts/understanding-serverless-jobs/
  Limites: https://www.scaleway.com/en/docs/serverless-jobs/concepts/jobs-limitations/
  API: https://www.scaleway.com/en/developers/api/serverless-jobs
  Tarifs: https://www.scaleway.com/en/pricing/serverless/
---

## Ce que c'est

Exécution d'un conteneur **jusqu'à son terme**, à la demande ou sur planification. Une *job definition* décrit l'image, la commande, les ressources et les variables ; chaque exécution est un *job run*. Aucun serveur ni point d'entrée HTTP.

### Fonctions

- **Déclencheurs CRON**, plusieurs par définition, avec fuseau horaire et commande propre.
- **Reprises automatiques** sur échec, avec une politique configurable.
- Références à [Secret Manager](#secret-manager) (20 au plus), variables injectées `SCW_SLS_*`.
- Alertes préconfigurées dans [Cockpit](#cockpit) (échec, CPU, mémoire).

### Limites

| Ressource | Limite |
|---|---|
| Durée d'une exécution | **24 h** |
| CPU / mémoire | 6 vCPU / 16 Go au plus (défaut : 1 120 mvCPU et 2 Go) |
| Stockage éphémère | 10 Go |
| Exécutions parallèles | 10 par Organization, 50 après vérification de l'identité (la page des limites indique 400) |
| Historique des exécutions | 60 jours |
| Architecture des images | `linux/amd64` seulement |

### Tarifs

| Poste | Prix HT | Offert par compte et par mois |
|---|---|---|
| CPU | 0,00001 € par vCPU-seconde | 200 000 vCPU-s |
| Mémoire | 0,000002 € par Go-seconde | 400 000 Go-s |

## À quoi ça sert

- ETL et traitements par lots, sauvegardes, migrations de base.
- Tâches planifiées : la combinaison habituelle avec une base et de l'Object Storage.

**À éviter** pour des services qui répondent à des requêtes ([Serverless Containers](#serverless-containers)) et pour des dépendances entre étapes : il n'y a pas de graphe de tâches, voir [Data Orchestrator](#data-orchestrator).

## Piloter

- **CLI** : `scw jobs definition create|start`, `scw jobs run get|wait|stop`, `scw jobs trigger`, `scw jobs secret`.
- **Terraform** : `scaleway_job_definition`, `scaleway_job_trigger`.
- **API** : Serverless Jobs `v1alpha2`, régionale ; le champ `command` est remplacé par `startup_command` et `args`.

> [!WARNING]
> Lancer un job qui tire une image du Registry ou lit des secrets exige les permissions correspondantes, en plus de `ServerlessJobsFullAccess`.

## Venant de GCP

Correspond aux **Cloud Run jobs** avec Cloud Scheduler intégré. Pas de tableau de tâches indexées comme les *tasks* d'un job Cloud Run : le parallélisme se fait en lançant plusieurs exécutions.

## Alternatives en logiciel libre

- **Kubernetes Jobs** et **CronJobs**.
- **Argo Workflows** : enchaînements de conteneurs.
