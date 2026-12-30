---
title: GPU Instances
subgroup: Calcul
statut: GA
gcp: Cloud GPUs (Compute Engine)
docs:
  Page produit: https://www.scaleway.com/en/gpu-instances/
  Documentation: https://www.scaleway.com/en/docs/gpu/
  Choisir une GPU Instance: https://www.scaleway.com/en/docs/gpu/reference-content/choosing-gpu-instance-type/
  MIG: https://www.scaleway.com/en/docs/gpu/how-to/use-nvidia-mig-technology/
  Scratch storage: https://www.scaleway.com/en/docs/gpu/how-to/use-scratch-storage-h100-instances/
  Tarifs: https://www.scaleway.com/en/pricing/gpu/
---

## Ce que c'est

[Instances](#instances) équipées de GPU NVIDIA, avec images système préparées (pilotes, `nvidia-docker`, CLI NGC, environnement Python).

| Type | GPU | VRAM totale | vCPU / RAM | Prix horaire HT |
|---|---|---|---|---|
| `L4-1-24G` à `L4-8-24G` | 1 à 8 L4 | 24 à 192 Go | 8 à 64 / 48 à 384 Go | 0,79 € à 6,30 € |
| `L40S-1-48G` à `-8-` | 1 à 8 L40S | 48 à 384 Go | 8 à 64 / 96 à 768 Go | 1,47 € à 11,76 € |
| `RTX4500B-1-32G` à `-4-` | 1 à 4 RTX PRO 4500 Blackwell | 32 à 128 Go | 12 à 48 / 84 à 336 Go | 1,41 € à 5,64 € |
| `RTX6000B-1-96G` à `-4-` | 1 à 4 RTX PRO 6000 Blackwell | 96 à 384 Go | 28 à 112 / 240 à 960 Go | 2,88 € à 11,52 € |
| `H100-1-80G`, `H100-2-80G` | 1 ou 2 H100 PCIe | 80 ou 160 Go | 24 à 48 / 240 à 480 Go | 2,87 € à 5,73 € |
| `H100-SXM-2/4/8-80G` | H100 SXM, NVLink | 160 à 640 Go | 32 à 128 / 240 à 960 Go | 6,62 € à 25,33 € |
| `B300-SXM-8-288G` | 8 B300, NVLink 5 | 2 304 Go | 224 / 3 840 Go | 60 € |
| `RENDER-S` | 1 P100 | 16 Go | 10 / 42 Go | 1,22 € |

Prix du catalogue à Paris (`fr-par-2`), convertis depuis un tarif à la minute.

- **Scratch storage** NVMe éphémère sur les L40S (1,6 à 12,8 To), H100 (3 à 12 To) et B300 (environ 24 To) : effacé à l'arrêt complet, conservé au redémarrage simple et au *stop in place*. Pas sur les L4.
- **MIG** (partition d'un GPU en 7 instances isolées au plus) sur H100 et B300, pas sur L4 ni L40S. Exploitable dans [Kapsule](#kapsule), qui permet aussi le *time-slicing*.
- **Migration H100** : Scaleway recommande de passer de `H100-2-80G` à `H100-SXM-2-80G`, mieux disponible.
- **Zones** : principalement Paris 2 (DC5) ; la disponibilité varie par type et les stocks peuvent manquer. Une *GPU Zone* à Copenhague avec des B300 est annoncée (octobre 2026).

### Facturation

**À la minute**, démarrage et veille compris (RENDER-S à l'heure). Une Instance éteinte n'est plus facturée, ses volumes et son IPv4 le restent.

## À quoi ça sert

| Besoin | Choix de départ (documentation) |
|---|---|
| Encodage vidéo, image | L4 |
| Inférence d'un LLM 7B | L4 x4 ou H100 |
| Inférence d'un LLM 70B | L4 x8, H100-2 |
| Fine-tuning, entraînement de vision | H100 SXM |
| Très grands modèles, multimodal | H100 SXM x8, B300 |

**À éviter** pour appeler un modèle open weight courant : les [Generative APIs](#generative-apis) facturent au jeton sans serveur à exploiter, et le [déploiement dédié](#generative-apis-dedicated) sert un modèle sans gérer la pile.

> [!WARNING]
> Une H100 oubliée coûte environ 2 100 € par mois. Éteindre ou supprimer après usage, et recopier les résultats hors du *scratch storage* avant l'arrêt.

## Piloter

Comme les [Instances](#instances) : `scw instance server create type=L4-1-24G image=IMAGE zone=fr-par-2`, `scaleway_instance_server`, API Instances. Changement de type possible à l'arrêt :

```bash
scw instance server update INSTANCE_ID commercial-type=H100-SXM-2-80G zone=fr-par-2
```

## Venant de GCP

- Comme sur Compute Engine avec les familles A et G : des types de machines à GPU prédéfinis.
- Pas de Spot, pas de réservations à la demande, pas de Dynamic Workload Scheduler.
- **Pas de TPU** ni d'accélérateur propre.

## Alternatives en logiciel libre

- **vLLM** : serveur d'inférence à déployer sur ces GPU.
- **NVIDIA GPU Operator** : gestion des pilotes dans Kubernetes (Apache 2.0).
- **SkyPilot** : lancement de travaux sur GPU chez plusieurs fournisseurs.
