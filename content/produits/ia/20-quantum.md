---
title: Quantum as a Service
subgroup: Quantique
statut: bêta publique
gcp: Quantum AI (rapprochement partiel)
docs:
  Page produit: https://www.scaleway.com/en/quantum-as-a-service/
  Documentation: https://www.scaleway.com/en/docs/quantum-computing/
  API: https://www.scaleway.com/en/developers/api/qaas
---

## Ce que c'est

Accès à la demande à des **processeurs quantiques** (QPU) de partenaires et à des **émulateurs** sur CPU et GPU, à Paris, par sessions.

- Fournisseurs : **Quandela** (photonique), **Pasqal** (atomes neutres), **IQM** (supraconducteurs), **AQT** (ions piégés).
- Outils : **Qiskit**, **Cirq**, **Perceval**, **Pulser**.
- Facturation à la minute, à l'heure, au circuit ou au tir selon la plateforme. Exemple : émulateur sur 16 cœurs 0,82 €/h ; certaines plateformes quantiques dépassent 10 € par minute.

## À quoi ça sert

Recherche, formation, prototypage d'algorithmes quantiques.

**À éviter** pour tout besoin de production classique.

## Piloter

SDK des bibliothèques citées avec le fournisseur Scaleway, API QaaS, console.

## Venant de GCP

Google donne accès à ses propres processeurs à des partenaires de recherche ; ici plusieurs technologies sont en libre-service.

## Alternatives en logiciel libre

- **Qiskit Aer**, **Cirq**, **Perceval** : simulateurs locaux.
