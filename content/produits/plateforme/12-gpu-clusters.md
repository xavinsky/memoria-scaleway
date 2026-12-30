---
title: GPU Clusters
subgroup: Calcul
aka: AI Supercomputers
statut: GA (sur demande commerciale)
gcp: AI Hypercomputer
docs:
  Page produit: https://www.scaleway.com/en/gpu-clusters/
  Clusters sur mesure: https://www.scaleway.com/en/custom-built-clusters/
  Clusters à la demande: https://www.scaleway.com/en/cluster-on-demand/
  Supercalculateur AMD en Suède: https://www.scaleway.com/en/news/scaleway-expands-ai-infrastructure-in-europe-with-new-amd-instinct-gpu-based-supercomputer-in-sweden/
---

## Ce que c'est

Grappes de GPU interconnectés, réservées par un contrat commercial. Deux formules :

- **Sur mesure** (*custom-built*) : matériel, réseau et stockage définis avec le client, engagement de 1 à 3 ans.
- **À la demande** : de 16 à 504 GPU H100 (NVIDIA HGX, NVLink et réseau Spectrum-X), d'une semaine à quelques mois.

Les grappes sont hébergées à **DC5** (région de Paris), centre à refroidissement adiabatique (PUE annoncé 1,16) alimenté en énergies renouvelables. L'ordonnancement **Slurm** est mis en avant. Un supercalculateur à base d'**AMD Instinct MI355X** (logiciel ROCm) est annoncé en Suède (octobre 2026).

Pas de tarif public ni d'API : le catalogue ne contient pas ces offres.

## À quoi ça sert

- Pré-entraînement de modèles de fondation, fine-tuning à grande échelle.
- Inférence à très gros volume sur ses propres poids.

**À éviter** en dessous d'une dizaine de GPU : des [GPU Instances](#gpu-instances) H100 SXM ou B300 à huit GPU couvrent le besoin sans contrat.

## Piloter

Contrat et accompagnement commercial. L'exploitation logicielle (Slurm, Kubernetes, stockage des jeux de données) se fait avec des outils libres.

## Venant de GCP

Correspond à l'**AI Hypercomputer** avec réservations. Pas de libre-service comparable aux *Cluster Director* ni de TPU.

## Alternatives en logiciel libre

- **Slurm** : ordonnanceur de calcul intensif (GPL).
- **Kueue** : files et quotas de jobs sur Kubernetes.
- **Ray**, **DeepSpeed** : distribution de l'entraînement.
