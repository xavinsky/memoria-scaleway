---
title: Local Storage
subgroup: Stockage
statut: GA
gcp: Local SSD (rapprochement partiel)
docs:
  Documentation: https://www.scaleway.com/en/docs/local-storage/
  Concepts: https://www.scaleway.com/en/docs/local-storage/concepts/
---

## Ce que c'est

Volume SSD placé **sur l'hyperviseur** de l'Instance, disponible sur certaines gammes. Latence plus faible que le Block Storage, redondance locale en **RAID 5** (contre trois répliques réseau).

Sa persistance est partielle :

- **arrêt** (*power off*) : les données sont copiées dans un stockage d'archive puis restaurées au démarrage ; l'arrêt et le démarrage sont donc longs ;
- **veille** (*standby*) : les données restent sur place, l'Instance reste facturée.

À ne pas confondre avec le **scratch storage** des [GPU Instances](#gpu-instances) et des gammes 3-X, **effacé** à l'arrêt.

Prix catalogue : environ 0,036 € HT par Go et par mois, snapshots au même prix.

## À quoi ça sert

Disque système ou cache d'une Instance qui demande une faible latence.

**À éviter** pour des données qui doivent survivre à l'Instance ou se déplacer : préférer le [Block Storage](#block-storage).

## Piloter

Volumes gérés par l'**API Instances** (`scw instance volume`, `scaleway_instance_volume`) et les snapshots d'Instances.

## Venant de GCP

Les Local SSD de Google sont éphémères ; ici le contenu survit à un arrêt par copie, au prix du temps d'arrêt.

## Alternatives en logiciel libre

- **LVM** et **mdadm** : gestion de volumes et RAID sur ses propres disques.
