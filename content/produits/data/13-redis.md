---
title: Managed Database for Redis
subgroup: Bases de données
statut: GA
gcp: Memorystore
docs:
  Page produit: https://www.scaleway.com/en/managed-database-for-redistm/
  Documentation: https://www.scaleway.com/en/docs/managed-databases-for-redis/
  Concepts: https://www.scaleway.com/en/docs/managed-databases-for-redis/concepts/
  Persistance des données: https://www.scaleway.com/en/docs/managed-databases-for-redis/reference-content/ensuring-data-persistence/
  Droits de l'utilisateur: https://www.scaleway.com/en/docs/managed-databases-for-redis/reference-content/default-user-permissions/
  API: https://www.scaleway.com/en/developers/api/managed-database-redis
---

## Ce que c'est

**Redis** managé, moteur en mémoire pour le cache et les données volatiles.

- **Trois topologies** : *standalone* (1 nœud) ; **haute disponibilité** (2 nœuds, réplication **asynchrone**) ; **cluster** (3 à 6 nœuds, chacun primaire d'une part des 16 384 *slots* et réplica d'un autre), pour répartir la charge. Le mode cluster demande un client compatible cluster.
- **Versions** : Redis 8.4 ; la 7.2 est dépréciée.
- **Persistance** : des *snapshots* Redis périodiques sur une configuration fixée par Scaleway (désactivables avec `disable-save`). La documentation précise qu'ils **ne garantissent pas la récupération** des données après incident : le service est destiné au cache.
- **Réseau** : points d'accès publics avec ACL, ou Private Network. En mode cluster, le Private Network se choisit à la création et ne se modifie plus. Ni routage VPC ni VPC Peering.
- **Un seul utilisateur**, aux droits non modifiables (on peut changer son nom et son mot de passe). TLS disponible.
- **Régions** : Paris, Amsterdam, Varsovie.

### Facturation

Par nœud, à l'heure, avec un tarif « nœud principal » et un tarif « nœud supplémentaire » plus bas. Repères hors taxes (Paris) :

| Type | Nœud principal | Nœud supplémentaire |
|---|---|---|
| `RED1-MICRO` | 0,048 € | 0,027 € |
| `RED1-S` | 0,205 € | 0,123 € |
| `RED1-M` | 0,274 € | 0,164 € |
| `RED1-XL` | 1,096 € | 0,658 € |

## À quoi ça sert

- Cache devant une base relationnelle ou une API lente.
- Sessions, compteurs, limitation de débit, classements, files de travaux légères.

**À éviter** comme base de référence : utiliser [PostgreSQL](#postgresql-mysql). Pour une file durable, préférer [Queues](#queues) ou [NATS](#nats).

## Piloter

- **CLI** : `scw redis cluster` (`create`, `connect`, `metrics`, `migrate`), `scw redis acl`, `scw redis setting`.
- **Terraform** : `scaleway_redis_cluster`.
- **API** : `/redis/v1/zones/{zone}/clusters`.

```python
import redis

r = redis.Redis(host="HOST", port=6379, username="USER", password="PASSWORD", ssl=True, ssl_ca_certs="ca.pem")
r.set("cle", "valeur", ex=300)
```

## Venant de GCP

- L'équivalent est **Memorystore** (Redis, Valkey). Pas d'offre Valkey ni Memcached.
- La ressource est **zonale**, et le service annonce un usage de cache, sans les options de persistance RDB/AOF au choix.

## Alternatives en logiciel libre

- **Valkey** : fork de Redis sous licence BSD, porté par la Linux Foundation.
- **Redis** 8 est aussi proposé sous licence AGPL par son éditeur.
- **Memcached** : cache clé-valeur simple.
