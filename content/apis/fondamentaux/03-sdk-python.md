---
title: SDK Python
docs:
  Scaleway Python software development kit (SDK): https://www.scaleway.com/en/docs/scaleway-sdk/python-sdk/
  Dépôt scaleway-sdk-python: https://github.com/scaleway/scaleway-sdk-python
---

`pip install scaleway` ([dépôt](https://github.com/scaleway/scaleway-sdk-python), annoncé en bêta).

## Créer un client

```python
from scaleway import Client

client = Client.from_config_file_and_env()   # fichier scw, puis variables SCW_*
```

## Une classe par produit et par version

```python
from scaleway.block.v1 import BlockV1API
from scaleway.block.v1.types import CreateVolumeRequestFromEmpty

api = BlockV1API(client)

volume = api.create_volume(
    zone="fr-par-2",
    name="data",
    perf_iops=5000,
    from_empty=CreateVolumeRequestFromEmpty(size=100 * 10**9),   # octets
)
volume = api.wait_for_volume(volume_id=volume.id, zone="fr-par-2")
```

## Listes

| Besoin | Méthode |
|---|---|
| Une page | `list_volumes(zone=..., page=1, page_size=50)` |
| Toutes les pages | `list_volumes_all(zone=...)` |

Pour un inventaire, boucler sur les zones : une liste n'en couvre qu'une.

```python
from scaleway.instance.v1 import InstanceV1API

instances = InstanceV1API(client)
for zone in ("fr-par-1", "fr-par-2", "fr-par-3", "nl-ams-1", "pl-waw-2"):
    for s in instances.list_servers_all(zone=zone):
        print(zone, s.name, s.state, s.commercial_type)
```

## Attendre un état

Beaucoup d'opérations sont asynchrones. Les méthodes `wait_for_*` relisent la ressource avec un délai croissant (1 à
30 s) et abandonnent après 300 s par défaut.

```python
from scaleway.rdb.v1 import RdbV1API
from scaleway_core.utils.waiter import WaitForOptions

rdb = RdbV1API(client)
instance = rdb.wait_for_instance(instance_id=ID, region="fr-par", options=WaitForOptions(timeout=1200))

if instance.status != "ready":
    raise RuntimeError(f"instance en état {instance.status}")
```

> [!WARNING]
> L'attente s'arrête dès que la ressource sort d'un état **transitoire** : elle peut donc rendre une ressource en
> erreur. Toujours vérifier le statut.

Toutes les API n'ont pas de méthode d'attente (celle des Instances n'en a pas) : écrire la boucle, avec un délai maximal.

## Ce que le SDK ne fait pas

- **Aucune relance automatique** d'une requête en échec.
- **Aucun délai d'attente** HTTP par défaut : un appel peut rester bloqué.

Voir [Erreurs, quotas et relances](#erreurs-quotas-relances).

Le paquet `scaleway-async` du même dépôt offre la version asynchrone.
