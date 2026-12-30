---
title: Dedibox
subgroup: Hébergement
statut: GA
gcp: aucun
docs:
  Page produit: https://www.scaleway.com/en/dedibox/
  Documentation: https://www.scaleway.com/en/docs/dedibox/
  Tarifs serveurs: https://www.scaleway.com/en/pricing/dedibox/
  Tarifs VPS: https://www.scaleway.com/en/pricing/dedibox-vps/
---

## Ce que c'est

Gamme historique de **serveurs dédiés** (ex-Online.net), au mois ou avec engagement de 12 à 36 mois, gérée dans la console **console.online.net**, intégrée en partie au reste de Scaleway.

- Cinq gammes : **Start**, **Pro**, **Core**, **Store**, **GPU**.
- Paris et Amsterdam, avec aussi un centre à Varsovie.
- Une IPv4 incluse, adresses en plus par *IP Failover* ; réseau privé **RPN**.
- **Dedibox VPS** : serveurs virtuels à partir de 4,99 € par mois selon la page tarifaire (l'entrée de gamme est affichée à 3,99 €).

## À quoi ça sert

Serveur dédié à budget fixe, pare-feu ou routeur, projets existants.

**À éviter** pour un nouveau projet qui a besoin d'API, de VPC ou de facturation horaire : [Elastic Metal](#elastic-metal) ou les [Instances](#instances).

## Piloter

Console Dedibox et son API propre ; `scw dedibox` dans le [CLI](#cli-scw).

## Venant de GCP

Aucun équivalent.

## Alternatives en logiciel libre

- **Proxmox VE** pour virtualiser un serveur dédié.
