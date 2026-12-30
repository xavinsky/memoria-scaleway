---
title: Serverless Functions
subgroup: Serverless
statut: GA
gcp: Cloud Run functions
docs:
  Page produit: https://www.scaleway.com/en/serverless-functions/
  Documentation: https://www.scaleway.com/en/docs/serverless-functions/
  Runtimes: https://www.scaleway.com/en/docs/serverless-functions/deployment/functions-runtimes/
  Limites: https://www.scaleway.com/en/docs/serverless-functions/concepts/functions-limitations/
  API: https://www.scaleway.com/en/developers/api/serverless-functions
  Tarifs: https://www.scaleway.com/en/pricing/serverless/
---

## Ce que c'est

Exécution de **code** (archive zip) sur un runtime fourni, à la demande, avec mise à l'échelle jusqu'à zéro. Les fonctions sont regroupées en *namespaces*.

### Runtimes disponibles

| Langage | Versions disponibles |
|---|---|
| Node.js | 22, 24, 26 |
| Python | 3.9, 3.11 à 3.14 |
| Go | 1.25, 1.26 |
| PHP | 8.4, 8.5 |
| Rust | 1.96 |

Un runtime passe par *deprecated*, *end of support* (plus de création) puis *end of life* (plus de mise à jour, la fonction tourne toujours).

### Limites

| Ressource | Limite |
|---|---|
| Requêtes simultanées par instance | **1** |
| Instances par fonction | 50 |
| Durée d'une requête | 10 s à 60 min |
| Charge utile | 6 Mio |
| Zip / code décompressé | 100 Mio / 500 Mio |
| Disque temporaire | 1 024 Mio |
| Invocations | 5 000 par seconde et par fonction |
| Durée de construction | 40 minutes |
| Private Network | 1 par fonction |

Les ports sortants 25 et 465 sont bloqués, sauf vers [Transactional Email](#transactional-email).

### Déclencheurs

HTTP, **CRON**, files [Queues](#queues), sujets [NATS](#nats). Les messages arrivent en `POST`.

### Tarifs

| Poste | Prix HT | Offert par compte et par mois |
|---|---|---|
| Requêtes | 0,15 € par million | 1 million |
| Consommation | 0,000017 € par Go-seconde | 400 000 Go-s |
| Instances gardées chaudes (`min-scale`) | 0,000005 € par Go-seconde | 400 000 Go-s |

Le prix des instances chaudes s'applique à la durée réservée par `min-scale`.

## À quoi ça sert

Petits traitements événementiels, webhooks, tâches planifiées courtes.

**À éviter** quand l'application a ses dépendances système ou doit traiter plusieurs requêtes par instance : un [Serverless Container](#serverless-containers) convient mieux.

## Piloter

- **CLI** : `scw function` (`namespace`, `function`, `deploy`, `trigger`, `runtime list`, `domain`, `token`).
- **Terraform** : `scaleway_function_namespace`, `scaleway_function`, `scaleway_function_trigger`, `scaleway_function_domain`.
- **API** : Serverless Functions, régionale.
- Outils : Serverless Framework, bibliothèques de test local par langage.

```python
def handle(event, context):
    return {"statusCode": 200, "body": "ok"}
```

## Venant de GCP

Correspond à **Cloud Run functions**. Les déclencheurs d'événements se limitent à HTTP, CRON, Queues et NATS : pas d'équivalent d'Eventarc sur les événements des produits.

## Alternatives en logiciel libre

- **Knative** : fonctions et conteneurs serverless sur Kubernetes (Apache 2.0).
- **Apache OpenWhisk** : plateforme de fonctions.
