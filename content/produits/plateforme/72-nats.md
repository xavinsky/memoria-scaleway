---
title: NATS
subgroup: Intégration
statut: GA
gcp: Pub/Sub (rapprochement partiel)
docs:
  Documentation: https://www.scaleway.com/en/docs/nats/
  FAQ: https://www.scaleway.com/en/docs/nats/faq/
---

## Ce que c'est

Service managé du système de messagerie libre **NATS** : publication et abonnement en temps réel, et **JetStream** pour la persistance et la relecture.

- Accès avec les clients NATS standard ; identifiants par fichier.
- Déclencheurs de [Serverless Functions](#serverless-functions) et [Containers](#serverless-containers).
- Métriques dans [Cockpit](#cockpit) ; le point de supervision de NATS n'est pas exposé.
- **Incompatible avec le VPC**.
- Prix HT : 0,01 € par Go transmis, plus le stockage persistant (0,0002 € par Go et par heure, environ 0,15 € par mois).

### Quotas

| Ressource | Limite |
|---|---|
| Comptes NATS | 10 par Organization |
| Stockage JetStream | **300 Mo** par compte |
| Stockage en mémoire | **aucun** |
| Message | 512 Ko |
| *Streams* | 50 par compte |
| Consommateurs | 50 par *stream* |

> [!WARNING]
> Avec 300 Mo, JetStream managé ne convient pas à une longue rétention : pour rejouer de gros volumes, [Kafka](#kafka).

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Communication entre microservices, *event sourcing*, journaux d'audit rejouables, IoT.

**À éviter** quand l'écosystème attendu est celui de Kafka : [Kafka](#kafka).

## Piloter

- **CLI** : `scw mnq nats` (`create-account`, `create-credentials`, `create-context`).
- **Terraform** : `scaleway_mnq_nats_account`, `scaleway_mnq_nats_credentials` ; le fournisseur `nats-io/jetstream` gère les *streams*.
- **API des messages** : clients NATS.

## Venant de GCP

Un système différent de Pub/Sub : sujets hiérarchiques, consommateurs JetStream. Le code est à adapter, il reste portable vers tout serveur NATS.

## Alternatives en logiciel libre

- **NATS Server** auto-hébergé (Apache 2.0).
