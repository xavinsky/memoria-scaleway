---
title: Load Balancer
subgroup: Réseau
statut: GA
gcp: Cloud Load Balancing
docs:
  Page produit: https://www.scaleway.com/en/load-balancer/
  Documentation: https://www.scaleway.com/en/docs/load-balancer/
  Limites: https://www.scaleway.com/en/docs/load-balancer/reference-content/load-balancers-limitations/
  Backends: https://www.scaleway.com/en/docs/load-balancer/reference-content/configuring-backends/
  HTTP/2 et HTTP/3: https://www.scaleway.com/en/docs/load-balancer/reference-content/http2-http3/
  API: https://www.scaleway.com/en/developers/api/load-balancer/zoned-api
---

## Ce que c'est

Répartiteur de charge managé **zonal**, public ou privé, pour tout protocole **TCP** (dont HTTP). **Pas d'UDP.** En cas de panne, une réplique est lancée et l'adresse réacheminée.

| Taille | Débit | Connexions simultanées | Backends hors Scaleway | Prix HT par heure |
|---|---|---|---|---|
| `LB-S` | 200 Mbit/s | 20 000 | non | 0,023 € |
| `LB-GP-M` | 500 Mbit/s | 50 000 | non | 0,054 € |
| `LB-GP-L` | 1 Gbit/s | 160 000 | oui | 0,094 € |
| `LB-GP-XL` | 4 Gbit/s | 3 000 000 | oui | 0,941 € |

Trafic illimité ; IPv4 en plus. Au plus 50 000 sessions TCP vers un même serveur et port de backend.

### Fonctions

- **Frontends**, **backends**, **routes** par en-tête `Host`, chemin ou SNI.
- Répartition *round robin* ou au moins de connexions, *sticky sessions*, **health checks**.
- TLS : terminaison (certificats Let's Encrypt générés ou importés), pontage ou passage direct ; Proxy Protocol.
- **ACL** sur ports et URL.
- HTTP/2 sur frontends et backends en TLS ; HTTP/3 sur les frontends en TLS seulement.
- Backends joints par adresse privée via le [Private Network](#vpc).
- Cache et WAF par [Edge Services](#edge-services).

## À quoi ça sert

Exposer des Instances ou un cluster [Kapsule](#kapsule) de façon redondante.

**À éviter** pour répartir entre régions, ou pour de l'UDP.

## Piloter

- **CLI** : `scw lb` (`lb`, `frontend`, `backend`, `route`, `certificate`, `acl`).
- **Terraform** : `scaleway_lb`, `scaleway_lb_backend`, `scaleway_lb_frontend`, `scaleway_lb_route`, `scaleway_lb_certificate`, `scaleway_lb_ip`.
- **API** : Load Balancer, zonale.

## Venant de GCP

Pas de répartiteur **global** à adresse anycast. L'offre tient lieu de répartiteur régional ; la taille se choisit à l'avance.

## Alternatives en logiciel libre

- **HAProxy** (GPL), **nginx** (BSD), **Traefik** et **Envoy** (MIT, Apache 2.0).
