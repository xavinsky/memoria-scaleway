---
title: Clusters for Apache Kafka
subgroup: Analytique
statut: GA
gcp: Managed Service for Apache Kafka
docs:
  Page produit: https://www.scaleway.com/en/clusters-for-apache-kafkar/
  Documentation: https://www.scaleway.com/en/docs/clusters-for-kafka/
  Concepts: https://www.scaleway.com/en/docs/clusters-for-kafka/concepts/
  Se connecter: https://www.scaleway.com/en/docs/clusters-for-kafka/how-to/connect-to-cluster/
  API: https://www.scaleway.com/en/developers/api/clusters-for-kafka
---

## Ce que c'est

**Apache Kafka** managé, sur le code open source : un cluster de *brokers* qui conserve des flux d'événements dans des *topics* répliqués.

- **Versions** : 4.0 et 4.1.
- **Nœuds** partagés ou dédiés, de 2 vCPU / 8 Go à 8 vCPU / 32 Go.
- **Multi-AZ** : brokers répartis sur **deux zones** d'une région, avec bascule automatique.
- **Stockage** Block Storage 5K, de 10 Go à 10 To par nœud, extensible après création.
- **Accès uniquement privé** : point d'accès dans un Private Network (port 9092), TLS avec le certificat du cluster.
- **Authentification** par **IAM** (clé d'API et jeux de permissions `KafkaProducerAccess`, `KafkaConsumerAccess`, `KafkaManagerAccess`, mécanisme `PLAIN`) ou par identifiant et mot de passe (`SCRAM-SHA-512`).
- **Taille** : 1 nœud, ou un multiple de 3 jusqu'à 30.
- **Limites** : le **nombre de nœuds ne change pas** après création ; **un seul utilisateur** par identifiant et mot de passe (l'IAM permet en revanche une clé par application).
- Topics, partitions, réplication et rétention se configurent avec les clients Kafka.
- **Régions** : Paris et Milan.

### Facturation

Par nœud et par heure, plus le stockage (0,000136 € par Go et par heure). Hors taxes, mono-zone puis multi-AZ :

| Type | Mono-AZ | Multi-AZ |
|---|---|---|
| `SHARED-2C-8G` | 0,152 € | 0,167 € |
| `SHARED-4C-16G` | 0,303 € | 0,333 € |
| `DEDICATED2-2C-8G` | 0,19 € | 0,209 € |

## À quoi ça sert

- Colonne vertébrale d'événements entre services, journal rejouable.
- Ingestion à haut débit avant un entrepôt ou un lac.
- Capture de changements (CDC) avec Kafka Connect auto-hébergé.

**À éviter** pour une simple file de tâches ([Queues](#queues)) ou un bus léger ([NATS](#nats)). Pour une diffusion événementielle avec abonnés HTTP, voir [Topics and Events](#topics-and-events).

> [!WARNING]
> Dimensionner le nombre de brokers dès la création, et trois au minimum pour répliquer chaque partition en trois copies. Préférer l'authentification IAM, avec une clé par application, à l'utilisateur unique partagé.

## Piloter

- **CLI** : `scw kafka cluster` (`create`, `update`, `get-ca`, `renew-ca`), `scw kafka node-type list`, `version list`.
- **Terraform** : `scaleway_kafka_cluster`.
- **API** : Clusters for Apache Kafka (version alpha).

```python
from confluent_kafka import Producer

producteur = Producer({
    "bootstrap.servers": "HOST:9092",
    "security.protocol": "SASL_SSL",
    "sasl.mechanism": "SCRAM-SHA-512",
    "sasl.username": "USER",
    "sasl.password": "PASSWORD",
    "ssl.ca.location": "ca.pem",
})
producteur.produce("commandes", key="42", value='{"montant": 10}')
producteur.flush()
```

Avec l'IAM : `sasl.mechanism` à `PLAIN` et la clé d'API en identifiants, selon la page de connexion.

## Venant de GCP

- Correspond à Managed Service for Apache Kafka.
- **Pub/Sub n'a pas d'équivalent unique** : Kafka pour le flux rejouable, Queues et Topics and Events pour la messagerie sans serveur.
- Pas de Kafka Connect managé.

## Alternatives en logiciel libre

- **Apache Kafka** avec l'opérateur **Strimzi** sur Kubernetes.
- **Apache Pulsar** : topics multi-locataires, stockage séparé.
- **NATS JetStream** : flux persistants, plus léger.
