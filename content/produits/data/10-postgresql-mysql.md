---
title: Managed Database for PostgreSQL and MySQL
subgroup: Bases de données
statut: GA
gcp: Cloud SQL
docs:
  Page produit: https://www.scaleway.com/en/managed-postgresql-mysql/
  Documentation: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/
  Concepts: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/concepts/
  Extensions PostgreSQL: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/postgresql-extensions/
  Versions PostgreSQL: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/pg-version-updates/
  Autoréparation: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/autohealing/
  API: https://www.scaleway.com/en/developers/api/managed-database-postgre-mysql
---

## Ce que c'est

Base relationnelle managée, moteur **PostgreSQL** ou **MySQL**. L'unité est la *Database Instance* : un nœud (ou deux) sur une image gérée par Scaleway, qui assure provisionnement, sauvegardes, maintenance et bascule. Une instance héberge plusieurs bases et utilisateurs.

- **Configurations.** *Standalone* (un nœud) ou **haute disponibilité** (un nœud de secours en réplication synchrone). Le passage vers la haute disponibilité est possible à tout moment, le retour en standalone ne l'est pas. Le nœud de secours ne sert aucune lecture. La FAQ précise que les deux nœuds sont dans le **même centre de données**, dans deux racks distincts : la haute disponibilité ne couvre pas la perte d'une zone.
- **Bascule.** Le nœud de secours reprend les écritures en 30 à 60 secondes selon la panne. Si le nœud principal reste hors service 700 secondes, un nouveau nœud de secours est créé (*autohealing*).
- **Read Replicas.** Copies en lecture seule, promotion manuelle.
- **Stockage.** **Block Storage** à 5 000 ou 15 000 IOPS, jusqu'à **15 To**, découplé du calcul. Le stockage local est réservé aux types de nœuds de première génération.
- **Chiffrement au repos** optionnel (LUKS, clé gérée par Scaleway), activable après coup, **irréversible**. L'activation recopie les données, environ 1 heure pour 100 Go, avec quelques secondes de coupure. Les mesures de Scaleway donnent environ **15 %** de débit en moins en transactionnel,
  jusqu'à 30 % en haute disponibilité. Les sauvegardes logiques ne sont pas chiffrées par ce mécanisme.
- **Sauvegardes.** Deux mécanismes : les *backups* logiques d'une base, exportables et stockables dans une autre région, et les *snapshots* du volume, instantanés quelle que soit la taille mais liés à leur localisation (100 par instance et par projet au plus, selon quotas). Les deux se programment avec une rétention (7 jours par défaut pour un snapshot) et **survivent à la suppression de l'instance** jusqu'à leur expiration.
- **Réseau.** Point d'accès public et/ou dans un **Private Network** (un seul par instance), adresse privée attribuée par IPAM, routage VPC entre réseaux privés. Pas d'IPv6.
- **Versions.** PostgreSQL jusqu'à 17 dans la documentation, avec la réplication logique comme éditeur (17) et comme abonné (16 et plus). La liste exacte des moteurs disponibles est donnée par l'API (`database-engines`).
- **Extensions PostgreSQL** : une cinquantaine, dont `pgvector`, `postgis`, `pgrouting`, `timescaledb`, `pg_cron`, `pgaudit`, `pg_stat_statements`, `postgres_fdw`.
- **Disponibilité visée** : 99,95 % en haute disponibilité, 99,5 % en standalone. Le SLA ne porte que sur les nœuds *Production Optimized*.
- **Montée de version** : mineures automatiques en maintenance ; une majeure crée un **clone** dans la nouvelle version,
  vers lequel on bascule le trafic.
- **Disque plein** : la base passe en **lecture seule** ; surveiller le volume et l'agrandir à temps.
- **IAM** : `RelationalDatabasesReadOnly` et `RelationalDatabasesFullAccess` portent sur la gestion, pas sur les données.
- **Régions** : Paris, Amsterdam, Varsovie, Milan selon le type de nœud.

### Facturation

À l'heure, en trois postes : le **nœud** (par zone), la **gestion** (par région) et le **stockage** (au Go). Repères hors taxes pour un nœud standalone, nœud et gestion additionnés :

| Type | vCPU / RAM | Prix horaire |
|---|---|---|
| `DB-DEV-S` | petite instance de développement | 0,0156 € |
| `DB-PLAY2-NANO` | usage intermittent | 0,0432 € |
| `DB-POP2-2C-8G` | 2 vCPU / 8 Go | 0,1434 € |
| `RDB-DEDICATED3-2C-8G` | 2 vCPU dédiés / 8 Go | 0,1582 € |
| `DB-POP2-8C-32G` | 8 vCPU / 32 Go | 0,6138 € |

Stockage Block 5K : 0,000136 € par Go et par heure (environ 0,10 € par mois) ; 15K : 0,000204 € ; snapshots : 0,000044 € ; sauvegardes : 0,00004 €.

### Quotas

5 instances par Organization, 10 après vérification de l'identité ; 50 règles d'ACL par instance.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

- Base applicative transactionnelle d'un service web, d'une API ou d'un SaaS.
- Base PostgreSQL « tout en un » d'une application d'IA modeste : relationnel, géographique (PostGIS), vecteurs (`pgvector`) et séries temporelles (TimescaleDB).
- Source d'un flux de changements vers d'autres systèmes par réplication logique.

**À éviter** pour l'analytique sur de gros volumes, où [Data Warehouse for ClickHouse](#data-warehouse) convient ; pour une base qui dort la plupart du temps, où [Serverless SQL Database](#serverless-sql) facture à l'usage ; pour un cache, voir [Managed Database for Redis](#redis). Une exigence de survie à la perte d'une zone demande un montage complémentaire (réplique, sauvegardes dans une autre région).

> [!WARNING]
> Une instance neuve accepte les connexions publiques depuis `0.0.0.0/0`. Restreindre les *Allowed IPs* ou supprimer le point d'accès public. Ces règles ne filtrent pas le trafic du Private Network : y isoler la base dans un réseau dédié.

## Piloter

- **CLI** : `scw rdb` (`instance`, `database`, `user`, `privilege`, `backup`, `snapshot`, `read-replica`, `acl`).
- **Terraform** : `scaleway_rdb_instance`, `scaleway_rdb_database`, `scaleway_rdb_user`, `scaleway_rdb_privilege`, `scaleway_rdb_acl`, `scaleway_rdb_read_replica`, `scaleway_rdb_snapshot`, `scaleway_rdb_database_backup`.
- **API** : `/rdb/v1/regions/{region}/instances`, avec `clone`, `upgrade`, `backups`, `endpoints`, `logs`.
- **Observabilité** : métriques et journaux dans [Cockpit](#cockpit).

La connexion se fait avec les clients standards (`psql`, `mysql`, pilotes PostgreSQL et MySQL). La base par défaut s'appelle `rdb`. Import par `pg_dump` / `pg_restore` ou `mysqldump`.

## Venant de GCP

- L'équivalent est **Cloud SQL** (PostgreSQL et MySQL). Pas de SQL Server, et rien qui corresponde à AlloyDB ou Spanner.
- La haute disponibilité de Cloud SQL est régionale (deux zones) ; ici elle reste dans un centre de données.
- Pas de *Cloud SQL Auth Proxy* ni d'authentification IAM à la base : utilisateurs et mots de passe du moteur, à ranger dans [Secret Manager](#secret-manager).
- L'accès privé passe par un Private Network du [VPC](#vpc), sans *Private Service Connect*.

## Alternatives en logiciel libre

- **PostgreSQL**, **MariaDB** : les moteurs eux-mêmes, à exploiter soi-même.
- **CloudNativePG** : opérateur Kubernetes pour PostgreSQL (bascule, sauvegardes), déployable sur [Kapsule](#kapsule).
- **Patroni** : haute disponibilité de PostgreSQL sur machines virtuelles.
- **pgBackRest** : sauvegardes et restauration à un instant donné.
