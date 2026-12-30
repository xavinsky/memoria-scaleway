---
title: Instances
subgroup: Calcul
statut: GA
gcp: Compute Engine
docs:
  Page produit: https://www.scaleway.com/en/virtual-instances/
  Documentation: https://www.scaleway.com/en/docs/instances/
  Concepts: https://www.scaleway.com/en/docs/instances/concepts/
  Choisir un type: https://www.scaleway.com/en/docs/instances/reference-content/choosing-instance-type/
  Catalogue des types: https://www.scaleway.com/en/docs/instances/reference-content/instances-datasheet/
  Cycle de vie des gammes: https://www.scaleway.com/en/docs/instances/reference-content/instance-lifecycle/
  Facturation: https://www.scaleway.com/en/docs/instances/reference-content/understanding-instance-pricing/
  API: https://www.scaleway.com/en/developers/api/instance
  Tarifs: https://www.scaleway.com/en/pricing/virtual-instances/
---

## Ce que c'est

Machines virtuelles, x86 (AMD EPYC) ou ARM (Ampere), rattachées à une **zone**. Les tailles sont prédéfinies : pas de type sur mesure.

### Gammes

| Gamme | Processeur | Profil | Usage |
|---|---|---|---|
| `STARDUST1`, `DEV1`, `PLAY2` | x86 partagé | 1 à 4 vCPU | développement, petits services |
| `BASIC2-A`, `BASIC3-X` | ARM ou x86 partagé | 2 à 16 vCPU | charges courantes à bas coût |
| `PRO2`, `POP2` | x86 | 2 à 64 vCPU | production générale |
| `STANDARD2-A`, `STANDARD3-X` | ARM ou x86 dédié | 2 à 64 vCPU | production, performance stable |
| `COMPUTE3-X`, `POP2-HC` | x86 dédié | 2 Go par vCPU, jusqu'à 96 vCPU | calcul |
| `MEMORY3-X`, `POP2-HM` | x86 dédié | 8 Go par vCPU, jusqu'à 64 vCPU et 512 Go | mémoire |
| `POP2-HN` | x86 dédié | débit réseau élevé | réseau |
| `POP2-WIN` | x86 | Windows Server inclus | Windows |

Les gammes **3-X** (EPYC 9005) sont les plus récentes et offrent jusqu'à 16 Gbit/s et un *scratch storage* NVMe éphémère. Les GPU sont décrits dans [GPU Instances](#gpu-instances).

### Composants

- **Stockage** : volumes [Block Storage](#block-storage) (démarrage sur Block) ou [stockage local](#local-storage) sur les gammes qui le permettent.
- **Images**, *snapshots*, **InstantApps** (images avec application installée), **cloud-init**.
- **Security groups** : pare-feu *stateful* ou *stateless*, appliqué à l'interface publique ou à une interface de Private Network (jusqu'à 8 interfaces par Instance).
- **Placement groups** : `max_availability` (hyperviseurs distincts) ou `low_latency`.
- **Modèles d'Instance** immuables et **Autoscaling groups** [!PREVERSION] : taille fixe ou ajustée sur le processeur et la mémoire, avec Load Balancer et remplacement des instances défaillantes. Régions Paris, Amsterdam, Varsovie ; la console se limite aux modèles sans GPU.
- **Adresses publiques** gérées par [IPAM](#ipam), IPv4 facturée, IPv6 gratuite. Nom DNS `INSTANCE_ID.pub.instances.scw.cloud`.
- Modes : **veille** (*standby*, ressources conservées et facturées), **arrêt** (données locales archivées, nœud libéré), **rescue**, **Instance protégée**.

SLA : 99,5 % sur les Instances dédiées couvertes et les GPU.

### Facturation

À l'heure, pour l'Instance, ses volumes et son IPv4 publique. Une Instance éteinte n'est plus facturée, **ses volumes et son IPv4 réservée le restent**. Les **Savings Plans** accordent jusqu'à 25 % contre un engagement de dépense horaire.

Repères hors taxes, Paris (`fr-par-2`), par heure, hors stockage et IP :

| Type | vCPU / RAM | Prix |
|---|---|---|
| `STARDUST1-S` (`fr-par-1`) | 1 / 1 Go | 0,0006 € |
| `DEV1-S` | 2 / 2 Go | 0,009 € |
| `BASIC3-X2C-8G` | 2 / 8 Go | 0,059 € |
| `STANDARD3-X2C-8G` | 2 / 8 Go | 0,081 € |
| `PRO2-S` | 8 / 32 Go | 0,223 € |
| `STANDARD3-X8C-32G` | 8 / 32 Go | 0,319 € |
| `COMPUTE3-X8C-16G` | 8 / 16 Go | 0,234 € |
| `MEMORY3-X8C-64G` | 8 / 64 Go | 0,453 € |

## À quoi ça sert

- Applications à état, serveurs classiques, outils auto-hébergés (CI, Airflow, bases non managées).
- Nœuds de calcul quand on veut maîtriser le système.

**À éviter** quand un conteneur sans serveur suffit ([Serverless Containers](#serverless-containers)) ou qu'il faut orchestrer de nombreux conteneurs ([Kapsule](#kapsule)). Pour du matériel dédié sans hyperviseur : [Elastic Metal](#elastic-metal).

> [!WARNING]
> Vérifier la gamme avant de choisir : les types passent par des états de fin de commercialisation puis de fin de vie, annoncés par courriel et dans la console.

## Piloter

- **CLI** : `scw instance` (`server`, `image`, `snapshot`, `security-group`, `placement-group`, `ip`).
- **Terraform** : `scaleway_instance_server`, `..._security_group`, `..._ip`, `..._volume`, `..._template`, `..._placement_group`, `..._private_nic` ; `scaleway_autoscaling_group`.
- **API** : Instances, zonale (`/instance/.../zones/{zone}/servers`).

```bash
scw instance server create type=BASIC3-X2C-4G image=ubuntu_noble zone=fr-par-2 name=web
```

## Venant de GCP

- Correspond à **Compute Engine**. Les *machine types* sur mesure n'existent pas ; les **Spot VMs** non plus.
- *Instance templates* et *managed instance groups* ont leur équivalent (modèles et Autoscaling groups, en bêta).
- Les *firewall rules* par tags deviennent des **security groups** attachés à l'Instance.
- Pas de *committed use discounts* par ressource : des Savings Plans sur la dépense.

## Alternatives en logiciel libre

- **Proxmox VE** : virtualisation sur ses propres serveurs.
- **OpenStack** : cloud privé complet.
- **KVM** avec **libvirt** : la brique de base.
