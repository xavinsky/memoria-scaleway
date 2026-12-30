---
title: Serverless Containers
subgroup: Serverless
statut: GA
gcp: Cloud Run
docs:
  Page produit: https://www.scaleway.com/en/serverless-containers/
  Documentation: https://www.scaleway.com/en/docs/serverless-containers/
  Limites: https://www.scaleway.com/en/docs/serverless-containers/concepts/containers-limitations/
  Autoscaling: https://www.scaleway.com/en/docs/serverless-containers/scaling-and-triggers/containers-autoscaling/
  Sandbox: https://www.scaleway.com/en/docs/serverless-containers/deployment/containers-sandbox/
  API: https://www.scaleway.com/en/developers/api/serverless-containers
  Tarifs: https://www.scaleway.com/en/pricing/serverless/
---

## Ce que c'est

Exécution d'une **image de conteneur** qui écoute en HTTP, sans serveur à gérer, avec mise à l'échelle automatique jusqu'à **zéro**. Les conteneurs sont regroupés en *namespaces*. Régions Paris, Amsterdam, Varsovie et Milan.

### Limites

| Ressource | Limite |
|---|---|
| CPU / mémoire | 70 à 6 000 mvCPU / 128 à 12 228 Mo |
| Instances par conteneur | 200 |
| Requêtes simultanées par instance | 80 (cible d'autoscaling) |
| Durée d'une requête | 10 s à 60 min |
| Disque temporaire | 24 000 Mio |
| Private Network | 1 par conteneur |
| Image | 1 Go décompressée recommandé au plus, `linux/amd64` |
| Invocations | 5 000 par seconde et par conteneur |
| Domaines personnalisés | 50 par conteneur |

Valeurs par défaut : 1 000 mvCPU et 2 Go. Les ports 25 et 465 (sortants), 8008, 8012, 8013, 8022, 8112, 9090 et 9091
sont réservés ; le conteneur écoute sur le port donné par `PORT`.

### Quotas

250 conteneurs, 25 *namespaces* (50 après vérification de l'identité), 60 Go de RAM au total puis 150 Go.

### Déploiements

Ni révisions ni retour arrière automatique. Si un déploiement échoue, la version précédente continue de servir
**24 heures au plus**.

> [!WARNING]
> Passé ces 24 heures, le conteneur en erreur est supprimé et le service **s'arrête** jusqu'au prochain déploiement
> réussi. Alerter sur les déploiements en échec.

### Mise à l'échelle

Sur **un seul** critère : concurrence, processeur ou mémoire. `min-scale` à 0 coupe les instances après 15 minutes d'inactivité ; avec un critère CPU ou RAM, le minimum est 1. Au maximum atteint, les requêtes sont mises en file puis rejetées (`503`).

### Déclencheurs et réseau

- HTTP, **CRON**, files [Queues](#queues), sujets [NATS](#nats).
- Domaines personnalisés ; accès public ou privé (jeton ou IAM) ; **point d'entrée privé** réservé au Private Network, et sortie vers le VPC.
- En-tête `X-Real-IP`, échange de clés post-quantique en TLS 1.3.

### Sandbox

La **v2** (gVisor) démarre plus vite mais n'implémente qu'une partie des appels système ; la v1 est héritée. En v2, `/tmp` est **en mémoire** et compte dans la limite du conteneur.

### Tarifs

| Poste | Prix HT | Offert par compte et par mois |
|---|---|---|
| CPU | 0,00001 € par vCPU-seconde | 200 000 vCPU-s |
| Mémoire | 0,000002 € par Go-seconde | 400 000 Go-s |

## À quoi ça sert

- API et sites web à trafic variable, webhooks, traitements déclenchés par message.
- Toute application conteneurisée sans état.

**À éviter** pour des traitements de plus d'une heure ([Serverless Jobs](#serverless-jobs)), des besoins de GPU (aucun), du stockage persistant ou un protocole autre que HTTP ([Kapsule](#kapsule), [Instances](#instances)).

## Piloter

- **CLI** : `scw container` (`namespace`, `container`, `deploy`, `trigger`, `domain`, `token`, `container logs`).
- **Terraform** : `scaleway_container_namespace`, `scaleway_container`, `scaleway_container_trigger`, `scaleway_container_domain`, `scaleway_container_token`.
- **API** : Serverless Containers `v1`, régionale (`v1beta1` dépréciée).
- Aussi : plugin `serverless-scaleway-functions` du Serverless Framework.

```bash
scw container deploy build-source=. name=mon-api port=8080
```

## Venant de GCP

- Correspond à **Cloud Run** (services). Les jobs Cloud Run sont un produit séparé ([Serverless Jobs](#serverless-jobs)).
- Pas de répartition de trafic entre révisions, pas de GPU, pas de facturation à la requête seule.
- Le déploiement depuis les sources passe par la CLI ; les images vivent dans le [Container Registry](#container-registry).

## Alternatives en logiciel libre

- **Knative** : conteneurs serverless sur Kubernetes (Apache 2.0).
- **KEDA** : mise à l'échelle à zéro sur événements.
