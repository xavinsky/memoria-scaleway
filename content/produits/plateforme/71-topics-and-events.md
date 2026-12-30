---
title: Topics and Events
subgroup: Intégration
aka: Messaging and Queuing (SNS)
statut: bêta publique
gcp: Pub/Sub (diffusion) et Eventarc (rapprochement partiel)
docs:
  Documentation: https://www.scaleway.com/en/docs/topics-and-events/
  FAQ: https://www.scaleway.com/en/docs/topics-and-events/faq/
---

## Ce que c'est

Publication et abonnement avec le **protocole AWS SNS**, implémentation propre à Scaleway. Un message publié sur un sujet est diffusé aux abonnés :

- clients HTTP(S) ;
- [Serverless Functions](#serverless-functions) et [Containers](#serverless-containers) ;
- files [Queues](#queues).

Toutes les fonctions de SNS ne sont pas reprises. **Incompatible avec le VPC**. Facturation au volume sortant vers les abonnés (catalogue : 0,01 € HT par Go).

### Quotas

50 topics par Project et 50 abonnés par topic.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Diffuser un événement à plusieurs traitements (*fan-out*), avec une file par consommateur.

**À éviter** pour rejouer des messages : [NATS](#nats) ou [Kafka](#kafka).

## Piloter

- **Terraform** : `scaleway_mnq_sns`, `..._credentials`, `..._topic`, `..._topic_subscription`.
- **API** : SDK AWS (`boto3.client("sns", endpoint_url=...)`) avec les identifiants du produit.

## Venant de GCP

Couvre la diffusion de Pub/Sub. Les produits Scaleway n'y publient pas leurs événements : pas d'équivalent d'Eventarc.

## Alternatives en logiciel libre

- **NATS** (Apache 2.0).
- **RabbitMQ** avec un *exchange* `fanout`.
