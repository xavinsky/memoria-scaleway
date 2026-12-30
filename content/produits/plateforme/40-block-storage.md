---
title: Block Storage
subgroup: Stockage
statut: GA
gcp: Persistent Disk / Hyperdisk
docs:
  Page produit: https://www.scaleway.com/en/block-storage/
  Documentation: https://www.scaleway.com/en/docs/block-storage/
  Comprendre Block Storage: https://www.scaleway.com/en/docs/block-storage/concepts/understanding-block-storage/
  Types de volumes: https://www.scaleway.com/en/docs/block-storage/concepts/volume-types/
  API: https://www.scaleway.com/en/developers/api/block
---

## Ce que c'est

Disques réseau persistants pour les [Instances](#instances), sur un SAN indépendant de l'hyperviseur. Volume **zonal**, données répliquées **3 fois**. Ils survivent à la suppression de l'Instance.

| Type | Performance | Prix HT par Go et par mois |
|---|---|---|
| Low Latency **5K** (`sbs_5k`) | 5 000 IOPS | environ 0,095 € |
| Low Latency **15K** (`sbs_15k`) | 15 000 IOPS | environ 0,129 € |
| *Legacy* (`b_ssd`) [!DECONSEILLE] | SSD d'ancienne génération | environ 0,095 € |
| Snapshot | | environ 0,036 € |

Facturation à l'heure sur la taille **provisionnée**. Montants mensuels calculés sur 730 h.

- Jusqu'à **15 To** par volume, 16 volumes par Instance (volume de démarrage compris).
- Agrandissement possible (puis étendre la partition dans l'Instance).
- **Boot-on-block** sur tous les types d'Instances.
- **Snapshots** indépendants du volume source, exportables et importables.
- Chiffrement avec une clé [Key Manager](#key-manager).
- SLA **99,9 %** sur les offres 5K et 15K ; certification **HDS** à Paris.

Pour passer d'un volume *legacy* à `sbs` : exporter un snapshot puis l'importer (l'identifiant change).

### Quotas

500 Go au total et 200 volumes, puis 5 000 Go et 5 000 volumes après vérification de l'identité.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Disques système, bases de données auto-hébergées, volumes persistants Kubernetes.

**À éviter** pour partager des fichiers entre plusieurs machines ([File Storage](#file-storage)) ou stocker de gros volumes peu modifiés ([Object Storage](#object-storage), bien moins cher).

## Piloter

- **CLI** : `scw block volume`, `scw block snapshot`, `scw block volume-type list`.
- **Terraform** : `scaleway_block_volume`, `scaleway_block_snapshot`.
- **API** : Block Storage, zonale. L'API Instances ne gère pas ces volumes.

```bash
scw block volume create name=data perf-iops=5000 from-empty.size=100GB zone=fr-par-2
```

## Venant de GCP

- Correspond à **Persistent Disk** et **Hyperdisk**, en deux niveaux de performance fixes.
- Pas de disque **régional** répliqué entre zones, pas de performance provisionnable à la carte, pas de montage multi-écriture.

## Alternatives en logiciel libre

- **Ceph** (RBD) : stockage bloc distribué (LGPL).
- **Longhorn** : volumes répliqués pour Kubernetes (CNCF).
- **OpenEBS** : stockage pour Kubernetes (Apache 2.0).
