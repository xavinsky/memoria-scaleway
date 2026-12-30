---
title: Déployer sur le serverless et sur Kapsule
docs:
  Create and deploy a container with the Scaleway CLI: https://www.scaleway.com/en/docs/serverless-containers/deployment/deploy-container-cli/
  Containers limitations: https://www.scaleway.com/en/docs/serverless-containers/concepts/containers-limitations/
  Deploying External Secrets on Kubernetes Kapsule: https://www.scaleway.com/en/docs/secret-manager/api-cli/external-secrets/
  Dépôt cert-manager-webhook-scaleway: https://github.com/scaleway/cert-manager-webhook-scaleway
  CLI scw container: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/container.md
  CLI scw function: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/function.md
  CLI scw jobs: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/jobs.md
  CLI scw k8s: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/k8s.md
---

## Serverless Containers

```bash
scw container container update CONTAINER_ID image=rg.fr-par.scw.cloud/boutique/api:$SHA -w
```

Ou changer l'étiquette dans [Terraform](#terraform). Il n'y a pas de répartition de trafic entre révisions : valider
sur un environnement séparé, et revenir en arrière en redéployant l'image précédente.

> [!WARNING]
> Après un déploiement en échec, l'ancienne version ne sert que **24 heures** ; ensuite le service s'arrête. La chaîne
> doit échouer bruyamment et une alerte le signaler.

## Functions et Jobs

- Functions : `scw function deploy`, ou le Serverless Framework avec son greffon Scaleway.
- Jobs : mettre à jour l'image de la *job definition* (`scw jobs definition update`), puis lancer.

## Kapsule en GitOps

```
CI : image ──> commit du manifeste ──> Argo CD ou Flux (dans le cluster) ──> déploiement
```

Le cluster tire ses manifestes : la CI ne détient aucun accès au cluster. Sinon, `scw k8s kubeconfig install` puis
`helm upgrade --install --atomic`, avec une application IAM limitée.

## Certificats

Le *webhook* DNS de Scaleway permet à **cert-manager** de valider un domaine hébergé chez
[Domains and DNS](#domains-dns), y compris pour des certificats génériques.

```bash
helm repo add scaleway https://helm.scw.cloud/
helm install scaleway-certmanager-webhook scaleway/scaleway-certmanager-webhook \
  --set secret.accessKey=$SCW_ACCESS_KEY --set secret.secretKey=$SCW_SECRET_KEY
```

L'émetteur désigne `groupName: acme.scaleway.com` et `solverName: scaleway`.

## Secrets

**External Secrets** recopie [Secret Manager](#secret-manager) dans le cluster :

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: secret-store
spec:
  provider:
    scaleway:
      region: fr-par
      projectId: PROJECT_ID
      accessKey:
        secretRef: {name: scwsm-secret, key: access-key}
      secretKey:
        secretRef: {name: scwsm-secret, key: secret-access-key}
```

## Mise en production sûre

- *Probes* de disponibilité, sinon le trafic arrive sur des pods pas prêts.
- Demandes et limites de ressources sur chaque conteneur.
- *PodDisruptionBudget* et plusieurs répliques sur plusieurs zones.
- Migrations de base **compatibles** avec la version précédente.
