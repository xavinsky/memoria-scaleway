---
title: scw, commandes par besoin
docs:
  Scaleway CLI Reference: https://www.scaleway.com/en/docs/scaleway-cli/reference-content/cli-reference/
  CLI scw account: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/account.md
  CLI scw container: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/container.md
  CLI scw dns: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/dns.md
  CLI scw iam: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/iam.md
  CLI scw instance: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/instance.md
  CLI scw jobs: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/jobs.md
  CLI scw k8s: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/k8s.md
  CLI scw lb: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/lb.md
  CLI scw object: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/object.md
  CLI scw rdb: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/rdb.md
  CLI scw vpc: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/vpc.md
---

## Compte et droits

```bash
scw account project list
scw account project create name=boutique-dev
scw iam application create name=api-boutique
scw iam api-key list
```

## Calcul et conteneurs

```bash
scw instance server list zone=fr-par-2
scw k8s cluster list
scw k8s kubeconfig install CLUSTER_ID
scw container container list
scw jobs definition list
```

## Données

```bash
scw rdb instance list
scw rdb backup list
scw object bucket list
scw object config install          # configure les clients S3
```

## Réseau

```bash
scw vpc private-network list
scw lb lb list
scw dns record list example.com
```

## Filtrer avec jq

```bash
scw instance server list -o json | jq -r '.[] | select(.state=="running") | .name'
```
