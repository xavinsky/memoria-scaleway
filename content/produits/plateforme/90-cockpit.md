---
title: Cockpit
subgroup: Exploitation
statut: GA
gcp: Cloud Monitoring, Cloud Logging et Cloud Trace
docs:
  Documentation: https://www.scaleway.com/en/docs/cockpit/
  FAQ: https://www.scaleway.com/en/docs/cockpit/faq/
  API: https://www.scaleway.com/en/developers/api/cockpit
  Tarifs: https://www.scaleway.com/en/pricing/managed-services/
---

## Ce que c'est

Observabilité managée fondée sur la pile **Grafana** : métriques (Mimir), journaux (Loki), traces. Activé dans chaque Project.

- **Données Scaleway** des produits intégrés : collectées automatiquement et gratuitement.
- **Données personnalisées** : envoyées par un agent (**Grafana Alloy**, OpenTelemetry), payantes.
- Rétention par défaut : **31 jours** pour les métriques, **7 jours** pour les journaux et les traces, extensible et facturée.
- Tableaux de bord préconfigurés, **alert manager**, alertes préconfigurées, accès à Grafana par les identifiants IAM.
- **Data exporter** vers Datadog ou tout collecteur OpenTelemetry.

Repères HT : journaux et traces personnalisés 0,35 € par Go ; métriques personnalisées de 0,15 à 0,08 € par million d'échantillons.

### Limites d'ingestion et de requête

| Données | Limite |
|---|---|
| Journaux : débit | 4 Mo par seconde |
| Journaux : ligne | 256 Ko |
| Journaux : étiquettes par série | 15 |
| Journaux : période d'une requête | 30 jours et 1 heure ; délai maximal d'1 minute |
| Métriques : débit | 25 000 échantillons par seconde (rafale 200 000) |

Au-delà du débit, les données sont **rejetées**.

## À quoi ça sert

Superviser infrastructure et applications sans exploiter Prometheus et Loki.

**À éviter** de compter sur 7 jours de journaux pour l'audit : exporter ou étendre la rétention.

## Piloter

- **CLI** : `scw cockpit` (`data-source`, `token`, `alert-manager`, `contact-point`).
- **Terraform** : `scaleway_cockpit_source`, `scaleway_cockpit_token`, `scaleway_cockpit_alert_manager`, `scaleway_cockpit_exporter`.
- **API** : Cockpit, régionale ; envoi aux formats Prometheus, Loki et OpenTelemetry.

## Venant de GCP

Les requêtes se font en **PromQL** et **LogQL**, avec Grafana. Pas de profileur ni de rapport d'erreurs intégrés.

## Alternatives en logiciel libre

- **Prometheus** (Apache 2.0).
- **Grafana**, **Loki**, **Tempo**, **Mimir** (AGPL 3.0).
- **OpenTelemetry** (Apache 2.0).
