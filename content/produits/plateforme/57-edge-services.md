---
title: Edge Services
subgroup: Réseau
statut: GA
gcp: Cloud CDN et Cloud Armor
docs:
  Page produit: https://www.scaleway.com/en/edge-services/
  Documentation: https://www.scaleway.com/en/docs/edge-services/
  Facturation: https://www.scaleway.com/en/docs/edge-services/reference-content/understanding-pricing/
  WAF: https://www.scaleway.com/en/docs/edge-services/reference-content/understanding-waf/
  API: https://www.scaleway.com/en/developers/api/edge-services
---

## Ce que c'est

Couche d'exposition HTTP placée devant un [Load Balancer](#load-balancer) ou un bucket [Object Storage](#object-storage) : **cache**, **WAF**, certificat TLS, domaine personnalisé. Configurée en **pipelines** d'étapes (DNS, TLS, cache, routage, WAF, backend).

- **WAF** fondé sur l'**OWASP Core Rule Set**, niveaux de paranoïa 1 à 4, mode blocage ou journalisation, exclusions par chemin ou méthode. Il filtre ce qui va au backend, pas les réponses servies par le cache.
- **WebSocket** vers un Load Balancer, à activer.

### Facturation

Abonnement mensuel par Project, avec un nombre de pipelines, un volume sorti du cache et des requêtes WAF inclus ; dépassements en sus.

| Formule | Prix catalogue HT par mois |
|---|---|
| Starter (WAF en option, 4 €) | 0,99 € |
| Professional | 12,99 € |
| Advanced | 109,99 € |

### Quotas

20 *pipelines* par Organization.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Accélérer un site statique servi depuis un bucket, protéger une application web.

**À éviter** quand une couverture mondiale par de nombreux points de présence est attendue : un CDN spécialisé.

## Piloter

- **CLI** : `scw edge-services` (`pipeline`, `cache-stage`, `waf-stage`, `tls-stage`, `dns-stage`).
- **Terraform** : `scaleway_edge_services_pipeline`, `..._cache_stage`, `..._waf_stage`, `..._plan`.
- **API** : Edge Services.

## Venant de GCP

Réunit une partie de **Cloud CDN** et de **Cloud Armor**. Pas de règles d'adaptation anti-DDoS personnalisables comparables.

## Alternatives en logiciel libre

- **Varnish** : cache HTTP (BSD).
- **ModSecurity** ou **Coraza** avec l'OWASP CRS : WAF (Apache 2.0).
