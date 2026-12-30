---
title: File Storage
subgroup: Stockage
statut: GA
gcp: Filestore
docs:
  Documentation: https://www.scaleway.com/en/docs/file-storage/
  Comprendre File Storage: https://www.scaleway.com/en/docs/file-storage/concepts/understanding-file-storage/
  Performances: https://www.scaleway.com/en/docs/file-storage/concepts/performance-scaling/
  Fonctions et limites: https://www.scaleway.com/en/docs/file-storage/reference-content/features-limitations/
  API: https://www.scaleway.com/en/developers/api/file-storage
---

## Ce que c'est

Système de fichiers partagé entre plusieurs [Instances](#instances), monté en **virtiofs** (pas de NFS, rien à configurer côté réseau). **Régional** par son rattachement (Paris, Amsterdam), trois copies des données **dans une seule zone**, chiffrement au repos.

- De **25 Go à 50 To**, redimensionnable (sans descendre sous l'espace utilisé).
- Performances proportionnelles à la taille, plafonnées à 2 To :

| | Départ (25 Go) | Par Go | Plafond |
|---|---|---|---|
| IOPS | 1 000 | +12 | 25 000 |
| Débit | 4 Mo/s | +0,1 Mo/s | 200 Mo/s |

- **Snapshots** facturés sur les données stockées.
- Pilote **CSI** pour [Kapsule](#kapsule) et Kosmos : `ReadWriteMany`.
- Environ 0,16 € HT par Go et par mois.

> [!WARNING]
> **Pas de verrouillage de fichiers** : `flock` et `fcntl` échouent (`ENOSYS`). Ne pas y placer de base de données (PostgreSQL, MySQL, SQLite).

## À quoi ça sert

Partager des poids de modèles et des jeux de données entre Instances, fichiers d'un CMS, volumes partagés Kubernetes.

**À éviter** pour les bases ([Block Storage](#block-storage)), les journaux volumineux et tout logiciel qui pose des verrous.

## Piloter

- **CLI** : `scw file filesystem`, rattachement via `scw instance server attach-filesystem`.
- **Terraform** : `scaleway_file_filesystem`.
- **API** : File Storage, régionale.

## Venant de GCP

Correspond à **Filestore**, mais sans NFS ni verrous. Pour un comportement NFS complet, héberger un serveur NFS sur une Instance.

## Alternatives en logiciel libre

- **Ceph** (CephFS).
- Serveur **NFS** du noyau Linux.
