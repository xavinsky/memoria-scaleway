---
title: Key Manager
subgroup: Sécurité et identité
statut: GA
gcp: Cloud KMS
docs:
  Page produit: https://www.scaleway.com/en/key-manager/
  Documentation: https://www.scaleway.com/en/docs/key-manager/
  Comprendre: https://www.scaleway.com/en/docs/key-manager/reference-content/understanding-key-manager/
  API: https://www.scaleway.com/en/developers/api/key-manager
---

## Ce que c'est

Gestion de clés de chiffrement. Hiérarchie à trois niveaux : clé racine, **clé de chiffrement de clés** (KEK, gérée par le service), **clé de données** (DEK) rendue en clair et chiffrée, à conserver chez soi.

| | Logicielle | HSM |
|---|---|---|
| Régions | toutes | Paris |
| Stockage d'une version (unité catalogue) | 0,000082 € | 0,00116 € |
| Usage | courant | exigences réglementaires |

Opérations : 0,03 € HT pour 10 000.

- Chiffrement symétrique et asymétrique, signature.
- **Post-quantique** : ML-KEM-768 et 1024, ML-DSA 44, 65 et 87.
- Rotation, suppression programmée ; récupérer une clé avant sa suppression coûte 0,01 €.
- **Import de matériel de clé** (BYOK) pour les clés logicielles seulement : une clé HSM est toujours générée dans le HSM.
- HSM certifiés **FIPS 140-3 niveau 3**.

### Quotas

| Ressource | Avec moyen de paiement | Identité vérifiée |
|---|---|---|
| Clés logicielles | 250 | 500 |
| Clés HSM | 100 | 250 |

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Chiffrer des volumes [Block Storage](#block-storage), des secrets ou ses propres données, signer.

## Piloter

- **CLI** : `scw keymanager key` (`create`, `generate-data-key`, `encrypt`, `decrypt`, `import-key-material`).
- **Terraform** : `scaleway_key_manager_key`, `scaleway_key_manager_key_material`.
- **API** : Key Manager, régionale.

## Venant de GCP

Correspond à **Cloud KMS** et à une partie de Cloud HSM. Le chiffrement avec sa propre clé (CMEK) ne concerne que certains produits.

## Alternatives en logiciel libre

- **OpenBao** (moteur *transit*).
- **SoftHSM** : HSM logiciel (BSD).
