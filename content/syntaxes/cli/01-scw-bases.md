---
title: scw, configuration et forme des commandes
docs:
  Scaleway Command Line Interface (CLI) - Quickstart: https://www.scaleway.com/en/docs/scaleway-cli/quickstart/
  Scaleway CLI Reference: https://www.scaleway.com/en/docs/scaleway-cli/reference-content/cli-reference/
  CLI scw config: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/config.md
  CLI scw init: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/init.md
  CLI scw instance: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/instance.md
---

```bash
scw init                                  # configurer
scw config info                           # voir la configuration active
scw -p prod instance server list          # utiliser un profil
scw PRODUIT RESSOURCE VERBE cle=valeur    # forme générale
scw instance server list zone=fr-par-1
scw instance server list --help
```

| Option | Effet |
|---|---|
| `-p PROFIL` | profil du fichier de configuration |
| `-o json` | sortie JSON |
| `-o human=Name,State` | colonnes choisies |
| `-w` | attendre la fin de l'opération, sur les commandes qui le proposent |
| `-D` | trace de débogage |

Les arguments s'écrivent `cle=valeur`, les objets avec un point (`from-empty.size=100GB`), les listes avec un indice
(`tags.0=prod`).

```bash
export SCW_ENABLE_BETA=1      # commandes en bêta
```
