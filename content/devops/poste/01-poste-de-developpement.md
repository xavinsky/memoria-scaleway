---
title: Le poste de développement
docs:
  Scaleway Command Line Interface (CLI) - Quickstart: https://www.scaleway.com/en/docs/scaleway-cli/quickstart/
  Scaleway CLI - Configuration file: https://www.scaleway.com/en/docs/scaleway-cli/reference-content/scaleway-configuration-file/
  Adding AI to Claude Code using Generative APIs: https://www.scaleway.com/en/docs/generative-apis/integrations/integrate-with-claude-code/
  CLI scw init: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/init.md
  CLI scw mcp: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/mcp.md
---

| Outil | Rôle |
|---|---|
| [CLI scw](#cli-scw) | piloter le compte |
| [Terraform ou OpenTofu](#terraform) | infrastructure |
| `kubectl`, `helm` | clusters |
| Docker ou Podman | images |
| `aws`, `rclone` | Object Storage |

## Un profil par environnement

```bash
scw init                                  # profil par défaut : dev
scw -p prod init
scw -p prod instance server list
export SCW_PROFILE=prod                   # pour les SDK et Terraform
```

Le fichier de configuration contient des clés secrètes : droits restreints, et jamais dans un dépôt. Utiliser une clé
**personnelle** à expiration, en lecture seule pour la production.

## Tester en local

| Service | En local |
|---|---|
| PostgreSQL, Redis, MongoDB | conteneurs des mêmes versions |
| Object Storage | un bucket de développement, ou un serveur compatible S3 |
| Queues | **ElasticMQ** |
| Generative APIs | une clé à budget limité ; aucun émulateur |
| Functions | les bibliothèques `serverless-functions-*` publiées par Scaleway |

## Assistant de code

- Les [Generative APIs](#generative-apis) se branchent dans Claude Code, OpenCode, Cursor, Continue ou GitHub
  Copilot : la documentation a une page par outil.
- `scw mcp` expose le CLI à un agent par **MCP** ; Scaleway publie aussi des *skills* (`scaleway-skills`).

> [!WARNING]
> Un agent qui a accès à `scw` agit avec les droits de la clé : lui donner une clé limitée à un Project de
> développement.
