---
title: Authentifier un appel
docs:
  How to create API keys: https://www.scaleway.com/en/docs/iam/credentials/create-api-keys/
  Permission sets: https://www.scaleway.com/en/docs/iam/policies-permissions/permission-sets/
  Using IAM API keys with Object Storage: https://www.scaleway.com/en/docs/iam/api-cli/using-api-key-object-storage/
  Scaleway CLI - Configuration file: https://www.scaleway.com/en/docs/scaleway-cli/reference-content/scaleway-configuration-file/
  CLI scw iam: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/iam.md
  CLI scw init: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/init.md
---

## La clé d'API

Une clé d'API [IAM](#iam) a deux parties : l'**access key** (identifiant, non sensible) et la **secret key**
(affichée une seule fois). Elle porte les droits de son **porteur**, utilisateur ou application ; la clé de l'Owner a
tous les droits.

| Service | Ce qu'on présente |
|---|---|
| API Scaleway | en-tête `X-Auth-Token: <secret key>` |
| Object Storage | access key et secret key, signature S3 |
| Generative APIs | secret key en clé d'API OpenAI |
| Container Registry | utilisateur `nologin`, secret key en mot de passe |
| Queues, Topics and Events | identifiants **propres au produit** |
| NATS | fichier d'identifiants du produit |

## Configuration des outils

CLI, SDK et Terraform lisent les mêmes sources.

| Variable | Rôle |
|---|---|
| `SCW_ACCESS_KEY`, `SCW_SECRET_KEY` | identifiants |
| `SCW_DEFAULT_ORGANIZATION_ID`, `SCW_DEFAULT_PROJECT_ID` | rattachement par défaut |
| `SCW_DEFAULT_REGION`, `SCW_DEFAULT_ZONE` | localisation par défaut |
| `SCW_PROFILE`, `SCW_CONFIG_PATH` | profil et fichier de configuration |

`scw init` crée le fichier de configuration.

## Dans une application déployée

Il n'y a pas d'identité attachée automatiquement à une Instance, un conteneur ou un pod : la clé est **fournie par
configuration**.

1. Créer une **application** IAM par service.
2. Lui attacher une policy limitée au Project et aux *permission sets* nécessaires.
3. Créer une clé avec **date d'expiration**.
4. La ranger dans [Secret Manager](#secret-manager) ou dans les variables secrètes du service.
5. La renouveler en créant la nouvelle avant de supprimer l'ancienne.

> [!WARNING]
> Une clé dans une image, un dépôt git ou un état Terraform partagé est à considérer comme compromise.

## Créer l'identité d'un service

```bash
scw iam application create name=api-boutique
scw iam policy create name=api-boutique application-id=APPLICATION_ID \
  rules.0.permission-set-names.0=ObjectStorageFullAccess \
  rules.0.project-ids.0=PROJECT_ID
scw iam api-key create application-id=APPLICATION_ID expires-at=+90d default-project-id=PROJECT_ID
```

La dernière commande affiche la secret key **une seule fois**. `default-project-id` fixe le Project utilisé par les
appels [S3](#s3-code) faits avec cette clé.

## Vérifier ce que peut une clé

| Réponse | Cause probable |
|---|---|
| 401 | clé supprimée, expirée ou mal copiée |
| 403 | *permission set* manquant, mauvais Project, ou condition non remplie |
| liste vide inattendue | mauvais Project, zone ou région |
