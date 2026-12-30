---
title: Messagerie en code
docs:
  Using Go, Python or Node.js with Scaleway Queues: https://www.scaleway.com/en/docs/queues/api-cli/python-node-queues/
  Using Go, Python or Node.js with Topics and Events: https://www.scaleway.com/en/docs/topics-and-events/api-cli/python-node-topics-events/
  NATS - Quickstart: https://www.scaleway.com/en/docs/nats/quickstart/
  How to connect to a Cluster for Apache Kafka®: https://www.scaleway.com/en/docs/clusters-for-kafka/how-to/connect-to-cluster/
---

| Service | Protocole | Bibliothèque |
|---|---|---|
| [Queues](#queues) | AWS SQS | `boto3` |
| [Topics and Events](#topics-and-events) | AWS SNS | `boto3` |
| [NATS](#nats) | NATS | `nats-py` |
| [Kafka](#kafka) | Kafka | `confluent-kafka` |

Chaque produit a ses identifiants et son point d'entrée, affichés dans la console.

## Queues : envoyer et recevoir

```python
import boto3

sqs = boto3.client("sqs", endpoint_url="https://sqs.mnq.fr-par.scaleway.com", region_name="fr-par",
                   aws_access_key_id=KEY, aws_secret_access_key=SECRET)

url = sqs.create_queue(QueueName="taches")["QueueUrl"]
sqs.send_message(QueueUrl=url, MessageBody="traiter 42")

reponse = sqs.receive_message(QueueUrl=url, MaxNumberOfMessages=10, WaitTimeSeconds=20)
for m in reponse.get("Messages", []):
    traiter(m["Body"])
    sqs.delete_message(QueueUrl=url, ReceiptHandle=m["ReceiptHandle"])
```

## Topics and Events : diffuser

```python
sns = boto3.client("sns", endpoint_url="https://sns.mnq.fr-par.scaleway.com", region_name="fr-par",
                   aws_access_key_id=KEY, aws_secret_access_key=SECRET)
sns.publish(TopicArn=TOPIC_ARN, Message="commande créée")
```

## NATS

```python
import nats

nc = await nats.connect(NATS_URL, user_credentials="nats.creds")
await nc.publish("commandes.creees", b"42")
await nc.drain()
```

## Kafka

```python
from confluent_kafka import Producer

p = Producer({
    "bootstrap.servers": BOOTSTRAP,        # port 9092
    "security.protocol": "SASL_SSL",
    "sasl.mechanisms": "SCRAM-SHA-512",
    "sasl.username": USER,
    "sasl.password": PASSWORD,
    "ssl.ca.location": "ca.pem",
})
p.produce("commandes", key="42", value="créée")
p.flush()
```

> [!TIP]
> Livraison « au moins une fois » : rendre le consommateur idempotent.
