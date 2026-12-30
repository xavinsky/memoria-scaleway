---
title: Cloud Essentials for RabbitMQ
subgroup: Intégration
statut: GA
gcp: aucun
docs:
  Documentation: https://www.scaleway.com/en/docs/rabbitmq/
  Concepts: https://www.scaleway.com/en/docs/rabbitmq/concepts/
  Ressources partagées ou dédiées: https://www.scaleway.com/en/docs/rabbitmq/reference-content/shared-vs-dedicated-resources/
---

## Ce que c'est

Broker **RabbitMQ** managé (AMQP 0-9-1), sur un ou plusieurs nœuds, en ressources partagées ou dédiées. La gamme **Cloud Essentials** vise un déploiement simple avec un jeu de fonctions réduit. Disponibilité générale depuis août 2026.

- *Exchanges*, *queues*, *bindings* de RabbitMQ.
- Un point d'accès public et un point d'accès privé au plus par déploiement.
- Utilisateurs gérés par la console ou l'API.

## À quoi ça sert

Applications déjà écrites pour AMQP, routage fin des messages.

**À éviter** pour une nouvelle application sans contrainte : [Queues](#queues) ou [NATS](#nats) se paient à l'usage.

## Piloter

- **CLI** : `scw messageq` (`deployment`, `endpoint`, `node-type list`).
- **Terraform** : `scaleway_messageq_deployment`, `scaleway_messageq_user`.
- **API des messages** : bibliothèques AMQP.

## Venant de GCP

Google ne propose pas de RabbitMQ managé en propre ; on passe par sa place de marché ou par GKE.

## Alternatives en logiciel libre

- **RabbitMQ** (MPL 2.0), avec son opérateur Kubernetes.
- **LavinMQ** : broker AMQP léger (Apache 2.0).
