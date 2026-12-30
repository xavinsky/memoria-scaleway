---
title: Chiffrement et secrets
docs:
  Understanding Scaleway Key Manager: https://www.scaleway.com/en/docs/key-manager/reference-content/understanding-key-manager/
  Secret encryption with Scaleway's Secret Manager: https://www.scaleway.com/en/docs/secret-manager/reference-content/data-encryption-with-secret-manager/
  Understanding encryption: https://www.scaleway.com/en/docs/object-storage/data-protection/understanding-encryption/
  Setting up Encryption at Rest for your Managed Databases with the Scaleway API: https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/api-cli/setting-up-encryption-at-rest/
---

| Besoin | Service |
|---|---|
| Mots de passe, jetons, certificats | [Secret Manager](#secret-manager) (64 Ko par secret) |
| Clés de chiffrement et de signature | [Key Manager](#key-manager) |
| Chiffrement des objets | SSE-ONE, SSE-KMS ou SSE-C |
| Données en transit | TLS sur les points d'accès |

## Choisir qui tient la clé

| Mode | La clé est chez | Ce qu'on gagne | Ce qu'on risque |
|---|---|---|---|
| Clés Scaleway (SSE-ONE) | Scaleway | rien à gérer | aucune maîtrise |
| Key Manager (SSE-KMS) | Scaleway, sous vos droits | traces, désactivation, rotation | supprimer la clé perd les données |
| HSM de Key Manager | matériel dédié, à Paris | exigences réglementaires | coût par version |
| Avant envoi, ou SSE-C | vous | Scaleway ne peut pas lire | perdre la clé perd tout |

## Chiffrement enveloppe

```
Key Manager ── génère ──> clé de données (en clair + chiffrée)
application : chiffre avec la clé en clair, range la clé chiffrée à côté des données, oublie la clé en clair
lecture     : fait déchiffrer la clé par Key Manager, puis déchiffre localement
```

Les données volumineuses ne transitent jamais par le service.

## Au repos selon les produits

| Produit | Chiffrement au repos |
|---|---|
| PostgreSQL et MySQL | **à activer**, irréversible |
| Object Storage | à demander (SSE) |
| Secret Manager | toujours |
| Autres | vérifier la fiche et la documentation |

## Rotation

Secrets : créer une nouvelle version, redéployer, désactiver l'ancienne. Clés d'API : voir
[Authentifier la chaîne](#authentifier-la-chaine).
