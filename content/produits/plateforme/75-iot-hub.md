---
title: IoT Hub
subgroup: Intégration
statut: GA
gcp: aucun
docs:
  Page produit: https://www.scaleway.com/en/iot-hub/
  Documentation: https://www.scaleway.com/en/docs/iot-hub/
  API: https://www.scaleway.com/en/developers/api/iot
---

## Ce que c'est

Broker **MQTT** managé pour objets connectés, à **Paris 1** seulement.

- Objets : **hubs**, **devices**, **routes** (vers d'autres services).
- Protocoles : MQTTS (8883), MQTT (1883), MQTT sur WebSocket (443 et 80).
- Authentification par **TLS mutuel** par défaut, un certificat par appareil.

| Formule | Hub par heure | Appareil | Par million de messages (unité catalogue) |
|---|---|---|---|
| Shared | gratuit | 0,00021 € | 0,735 € |
| Dedicated | 0,021 € | inclus | 0,735 € |
| High Availability | 0,0525 € | inclus | 0,735 € |

## À quoi ça sert

Collecter la télémétrie de capteurs et la pousser vers une base ou un stockage.

**À éviter** hors MQTT, ou si les appareils sont loin de la France et sensibles à la latence.

## Piloter

- **CLI** : `scw iot` (`hub`, `device`, `route`).
- **Terraform** : `scaleway_iot_hub`, `scaleway_iot_device`, `scaleway_iot_route`, `scaleway_iot_network`.
- **API** : IoT, régionale.

## Venant de GCP

Google a retiré IoT Core ; il n'y a plus d'équivalent direct.

## Alternatives en logiciel libre

- **Eclipse Mosquitto** (EPL 2.0 / EDL).
- **VerneMQ** (Apache 2.0).
