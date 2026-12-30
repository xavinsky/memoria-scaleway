---
title: Streaming
docs:
  Clusters for Apache Kafka® - Concepts: https://www.scaleway.com/en/docs/clusters-for-kafka/concepts/
  NATS Limitations: https://www.scaleway.com/en/docs/nats/reference-content/limitations/
  Queues Limitations: https://www.scaleway.com/en/docs/queues/reference-content/limitations/
  Topics and Events Limitations: https://www.scaleway.com/en/docs/topics-and-events/reference-content/limitations/
  Clusters for Apache Spark™ - Concepts: https://www.scaleway.com/en/docs/apache-spark/concepts/
---

Un flux relie des **producteurs** à des **consommateurs** par un bus. Scaleway fournit les bus ; le traitement de flux
est à héberger.

```
producteurs ──> bus (Kafka, NATS, Queues) ──> consommateurs ──> ClickHouse, PostgreSQL, Object Storage
                                                    │
                                        messages rejetés ──> file ou sujet d'erreur
```

## Choisir le bus

| | [Kafka](#kafka) | [NATS](#nats) | [Queues](#queues) | [Topics and Events](#topics-and-events) |
|---|---|---|---|---|
| Modèle | journal partitionné | sujets, flux JetStream | file de travaux | diffusion |
| Rejouer | oui | oui avec JetStream | non | non |
| Plusieurs lecteurs indépendants | oui | oui | non | oui (abonnements) |
| Ordre | par partition | par flux | files FIFO | topics FIFO |
| Facturation | nœuds à l'heure | au volume | à la requête | à la requête |
| Accès | réseau privé seulement | public | public | public |

- **Journal rejouable, plusieurs équipes** : Kafka.
- **Messages de services, peu de volume, sans serveur à dimensionner** : NATS. Son stockage JetStream est limité à
  **300 Mo** par compte : pas de longue rétention.
- **Travaux à répartir** : Queues.
- **Un événement, plusieurs destinataires** : Topics and Events.

## Écrire le consommateur

```python
from confluent_kafka import Consumer

c = Consumer({
    "bootstrap.servers": BOOTSTRAP, "security.protocol": "SASL_SSL",
    "sasl.mechanisms": "SCRAM-SHA-512", "sasl.username": USER, "sasl.password": PASSWORD,
    "ssl.ca.location": "ca.pem",
    "group.id": "vers-clickhouse", "enable.auto.commit": False, "auto.offset.reset": "earliest",
})
c.subscribe(["commandes"])

while True:
    lot = c.consume(num_messages=5000, timeout=5)
    if not lot:
        continue
    inserer([decoder(m) for m in lot if not m.error()])   # écriture groupée
    c.commit()                                            # après l'écriture, pas avant
```

Valider la position **après** l'écriture donne une livraison « au moins une fois » : l'écriture doit supporter les
doublons.

## Dédoublonner à l'arrivée

```sql
CREATE TABLE evenements
(id UUID, type LowCardinality(String), recu_le DateTime64(3), charge String)
ENGINE = ReplacingMergeTree(recu_le)
PARTITION BY toYYYYMM(recu_le) ORDER BY id;

SELECT count() FROM evenements FINAL;   -- résultat exact malgré les doublons
```

La clé de partition doit être la même pour les deux copies d'un événement, sinon elles ne fusionnent jamais.

## Fenêtres et jointures

| Besoin | Solution |
|---|---|
| Totaux par minute, affichés | vue matérialisée ClickHouse alimentée à l'insertion |
| Fenêtres glissantes, sessions, jointure de flux, état | **Apache Flink** sur [Kapsule](#kapsule) |
| Équipe déjà sur Spark | Structured Streaming, sur un cluster hébergé sur Kapsule |

[Spark managé](#spark) est orienté notebooks et lots : pour un flux permanent, héberger le moteur.

## Exploiter

- Surveiller le **retard** des groupes de consommateurs et l'âge du plus vieux message.
- Prévoir un sujet ou une file d'**erreurs** et un moyen de rejouer.
- Fixer le nombre de **partitions** d'après le débit visé et le nombre de consommateurs.
- Kafka managé : le **nombre de nœuds ne change pas** après création, dimensionner d'emblée.

## Alternatives en logiciel libre

- **Apache Kafka** avec **Strimzi**, **Apache Pulsar**.
- **Apache Flink**, **Apache Beam**.
- **Redpanda** n'est pas libre (BSL).
