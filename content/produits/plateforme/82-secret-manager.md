---
title: Secret Manager
subgroup: Sécurité et identité
statut: GA
gcp: Secret Manager
docs:
  Page produit: https://www.scaleway.com/en/secret-manager/
  Documentation: https://www.scaleway.com/en/docs/secret-manager/
  FAQ: https://www.scaleway.com/en/docs/secret-manager/faq/
  API: https://www.scaleway.com/en/developers/api/secret-manager
---

## Ce que c'est

Coffre de secrets **versionnés** (mots de passe, clés, certificats, JSON), **64 Ko** au plus chacun. Régional, répliqué entre zones ; chiffrement enveloppe AES-256, avec en option une clé [Key Manager](#key-manager).

- Protection contre la suppression, suppression programmée et restauration.
- Accès réglé par [IAM](#iam).
- Prix HT : 0,00006 € par version (unité catalogue), 0,03 € pour 10 000 accès, 0,01 € par version restaurée. Les versions désactivées restent facturées.

### Quotas

| Ressource | Avec moyen de paiement | Identité vérifiée |
|---|---|---|
| Secrets | 250 | 500 |
| Versions par secret | 20 | 20 |
| Accès | 300 000 | 750 000 |

Avec 20 versions au plus, la rotation doit **supprimer** les anciennes.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Ne garder aucun mot de passe dans le code ni dans les images.

## Piloter

- **CLI** : `scw secret secret create`, `scw secret version`.
- **Terraform** : `scaleway_secret`, `scaleway_secret_version`.
- **API** : Secret Manager, régionale.
- Consommé par [Serverless Jobs](#serverless-jobs) et, dans Kubernetes, par **External Secrets**.

## Venant de GCP

Même nom, même usage. Pas de rotation planifiée avec notification équivalente.

## Alternatives en logiciel libre

- **OpenBao** (MPL 2.0) : fork libre de Vault.
- **SOPS** : secrets chiffrés dans git (MPL 2.0).
