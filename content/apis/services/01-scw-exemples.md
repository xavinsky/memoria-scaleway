---
title: Le CLI scw par l'exemple
docs:
  Scaleway Command Line Interface (CLI) - Quickstart: https://www.scaleway.com/en/docs/scaleway-cli/quickstart/
  CLI scw account: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/account.md
  CLI scw baremetal: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/baremetal.md
  CLI scw block: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/block.md
  CLI scw container: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/container.md
  CLI scw init: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/init.md
  CLI scw instance: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/instance.md
  CLI scw k8s: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/k8s.md
---

Présentation : [Scaleway CLI](#cli-scw).

| Objectif | Commande |
|---|---|
| Configurer le poste | `scw init` |
| Lister les Projects | `scw account project list` |
| Lister les Instances d'une zone | `scw instance server list zone=fr-par-2` |
| Créer un volume | `scw block volume create name=data perf-iops=5000 from-empty.size=100GB` |
| Installer le kubeconfig | `scw k8s kubeconfig install CLUSTER_ID` |
| Déployer un conteneur depuis les sources | `scw container deploy build-source=. name=mon-api port=8080` |
| Voir les offres bare metal | `scw baremetal offer list zone=fr-par-2` |
| Exploiter la sortie | ajouter `-o json` puis `jq` |

```bash
scw instance server list zone=fr-par-2 -o json | jq -r '.[] | [.name, .state] | @tsv'
```

`scw PRODUIT RESSOURCE VERBE --help` donne les arguments de chaque commande.
