---
title: Apple silicon
subgroup: Bare metal
statut: GA
gcp: aucun
docs:
  Page produit: https://www.scaleway.com/en/apple-mac-mini/
  Documentation: https://www.scaleway.com/en/docs/apple-silicon/
  Comprendre Apple silicon: https://www.scaleway.com/en/docs/apple-silicon/concepts/understanding-apple-silicon/
  FAQ: https://www.scaleway.com/en/docs/apple-silicon/faq/
  API: https://www.scaleway.com/en/developers/api/apple-silicon
  Tarifs: https://www.scaleway.com/en/pricing/apple-silicon/
---

## Ce que c'est

**Mac mini** physiques loués à la demande (M1, M2, M2 Pro, M4, M4 Pro), à Paris. Une vraie machine sous macOS, sans virtualisation, accessible par SSH ou bureau à distance depuis le navigateur.

- macOS au choix (jusqu'à macOS 27), Xcode et MacPorts préinstallés ; image **Dev OS** alignée sur les runners macOS de GitHub Actions.
- **Asahi Linux** sur les M2 Pro (expérimental, sans pilote pour le NPU).
- Raccordement facultatif à un Private Network (option payante).
- Jusqu'à 10 Gbit/s de débit public sur certains modèles M4.
- Limites : pas d'accès physique, donc ni mode de récupération, ni désactivation de SIP, ni FileVault utilisable. Pour désactiver SIP, passer par une VM avec **UTM**.

### Facturation

À l'heure avec **24 heures minimum** (contrainte de licence Apple, sauf sous Asahi Linux), ou au mois avec engagement renouvelé. La machine est facturée tant qu'elle n'est pas supprimée. Avec un engagement mensuel, la suppression se **programme** à la date anniversaire. Repères catalogue hors taxes par mois : de 75 € (M1, 8 Go) à 335 € (M4 Pro, 64 Go).

## À quoi ça sert

- Compiler, tester et signer des applications iOS et macOS.
- Runners de CI (GitHub Actions, GitLab).
- Tests de profils MDM, inférence locale sur le GPU Apple.

**À éviter** pour tout ce qui peut tourner sous Linux : une [Instance](#instances) coûte moins cher et se supprime à l'heure.

## Piloter

- **CLI** : `scw apple-silicon server create|list|reboot|reinstall|delete`, `scw apple-silicon os list`.
- **Terraform** : `scaleway_apple_silicon_server`.
- **API** : Apple silicon, zonale.

## Venant de GCP

Aucun équivalent : Google Cloud ne loue pas de Mac.

## Alternatives en logiciel libre

- **UTM** (Apache 2.0) : virtualisation sur ses propres Mac.
- **Asahi Linux** pour faire tourner Linux sur du matériel Apple.
