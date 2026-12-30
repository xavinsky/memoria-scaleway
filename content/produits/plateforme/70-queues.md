---
title: Queues
subgroup: Intégration
aka: Messaging and Queuing (SQS)
statut: GA
gcp: Pub/Sub (abonnement pull) ou Cloud Tasks
docs:
  Page produit: https://www.scaleway.com/en/queues/
  Documentation: https://www.scaleway.com/en/docs/queues/
  FAQ: https://www.scaleway.com/en/docs/queues/faq/
---

## Ce que c'est

Files de messages managées parlant le **protocole AWS SQS**, avec une implémentation propre à Scaleway. Compatible avec les SDK AWS, KEDA, Symfony : il suffit de changer l'URL et la région. Paris et Amsterdam.

- Files standard et **FIFO** ; *dead letter queues*.
- FIFO : un seul message en cours à la fois par file, pas de `MessageGroupId`.
- **Quotas par défaut** : **100 Mo** de stockage et **50 files** par Project (augmentables sur demande).
- Déclencheurs de [Serverless Functions](#serverless-functions) et [Containers](#serverless-containers).
- Prix : 0,01 € HT par Go de messages.

### Quotas

| Ressource | Limite |
|---|---|
| Message | 256 Ko |
| Rétention | 14 jours au plus |
| Délai de visibilité | 12 heures au plus |
| Stockage | 100 Mo par Project, *dead letter queues* comprises |
| Files | 50 par Project |

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Découpler un producteur d'un traitement asynchrone, lisser les pics.

**À éviter** pour conserver beaucoup de données ou les rejouer : [NATS](#nats) (JetStream) ou [Kafka](#kafka).

## Piloter

- Identifiants propres à Queues, créés dans le Project.
- **Terraform** : `scaleway_mnq_sqs`, `scaleway_mnq_sqs_credentials`, `scaleway_mnq_sqs_queue`.
- **API des messages** : SDK AWS ou CLI `aws sqs`.

```python
import boto3

sqs = boto3.client("sqs", endpoint_url=ENDPOINT, region_name="fr-par",
                   aws_access_key_id=KEY, aws_secret_access_key=SECRET)
sqs.send_message(QueueUrl=QUEUE_URL, MessageBody="bonjour")
```

## Venant de GCP

Plus simple que Pub/Sub : une file, des consommateurs qui la sondent, sans abonnements multiples, filtres ni export vers un entrepôt. La diffusion passe par [Topics and Events](#topics-and-events).

## Alternatives en logiciel libre

- **RabbitMQ** (MPL 2.0).
- **ElasticMQ** : émulateur SQS (Apache 2.0).
