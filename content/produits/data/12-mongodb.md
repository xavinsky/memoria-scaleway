---
title: Managed MongoDB
subgroup: Bases de données
statut: GA
gcp: Firestore (compatibilité MongoDB)
docs:
  Page produit: https://www.scaleway.com/en/managed-mongodb/
  Documentation: https://www.scaleway.com/en/docs/managed-mongodb-databases/
  Concepts: https://www.scaleway.com/en/docs/managed-mongodb-databases/concepts/
  Migrer: https://www.scaleway.com/en/docs/managed-mongodb-databases/additional-content/migrating-to-managed-mongodb/
  API: https://www.scaleway.com/en/developers/api/managed-database-mongodb
---

## Ce que c'est

Base documentaire **MongoDB** managée, avec le vrai moteur MongoDB (offre certifiée par l'éditeur). L'unité est la *Database Instance*.

- **Configurations** : *replica set* à 1 nœud (sans redondance) ou à **3 nœuds** (un primaire, deux secondaires, bascule automatique), la base de toute production.
- **Versions** : MongoDB 7.0 et 8.0.
- **Stockage** : Block Storage 5 000 ou 15 000 IOPS, extensible jusqu'à **15 To** sans changer de nœud.
- **Snapshots** instantanés, avec politique d'automatisation configurable par l'API ; ils restent dans la localisation des données.
- **Réseau** : point d'accès public ou Private Network.
- **Utilisateurs** multiples avec rôles, gérés par la console ou l'API.
- **Régions** : Paris pour les nœuds tarifés au catalogue.

### Facturation

Par nœud et par heure, plus le stockage et les frais de gestion. Repères hors taxes par nœud (Paris) :

| Type | Prix horaire |
|---|---|
| `PLAY2-NANO` | 0,04 € |
| `PRO2-XXS` | 0,093 € |
| `POP2-2C-8G` | 0,111 € |
| `POP2-8C-32G` | 0,485 € |

Stockage : 0,000136 € (5K) ou 0,000204 € (15K) par Go et par heure ; snapshots 0,000044 €. Un essai gratuit de 30 jours couvre jusqu'à 3 instances `PLAY2-NANO` et 50 Go.

## À quoi ça sert

- Applications déjà écrites pour MongoDB, catalogues, profils, contenus à schéma variable.
- Reprise d'un MongoDB auto-hébergé ou Atlas sans changer de pilote.

**À éviter** quand les données sont relationnelles : [PostgreSQL](#postgresql-mysql) avec `jsonb` couvre aussi beaucoup de besoins documentaires. Pas de partitionnement horizontal (*sharding*) documenté.

## Piloter

- **CLI** : `scw mongodb` (`instance`, `user`, `snapshot`, `endpoint`, `node-type`, `version`).
- **Terraform** : `scaleway_mongodb_instance`, `scaleway_mongodb_user`, `scaleway_mongodb_snapshot`.
- **API** : `/mongodb/v1/regions/{region}/instances`. La version `v1` porte les nouveautés.
- **Observabilité** : tableau de bord *MongoDB Overview* dans [Cockpit](#cockpit).

```python
from pymongo import MongoClient

client = MongoClient("mongodb+srv://USER:PASSWORD@HOST/", tls=True, tlsCAFile="ca.pem")
client["app"]["clients"].insert_one({"nom": "Exemple"})
```

Le certificat se récupère par `scw mongodb instance get-certificate`. La chaîne de connexion exacte est affichée dans la console.

## Venant de GCP

- Google n'a pas de MongoDB natif : on passe par MongoDB Atlas (marketplace) ou par Firestore en mode compatible MongoDB, qui est un autre moteur. Ici le moteur est MongoDB.
- Le modèle est une instance provisionnée, pas un service serverless facturé à l'opération.

## Alternatives en logiciel libre

- **FerretDB** : protocole MongoDB au-dessus de PostgreSQL (Apache 2.0).
- **PostgreSQL** avec `jsonb` et index GIN.
- **Apache CouchDB** : base documentaire avec réplication multi-maître.

MongoDB Community Server est sous licence SSPL, qui n'est pas une licence libre.
