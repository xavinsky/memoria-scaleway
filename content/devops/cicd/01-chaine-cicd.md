---
title: La chaîne CI/CD
docs:
  Dépôt action-scw: https://github.com/scaleway/action-scw
  Dépôt action-scw-secret: https://github.com/scaleway/action-scw-secret
  Dépôt scw-serverless-container-action: https://github.com/scaleway/scw-serverless-container-action
  CLI scw container: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/container.md
---

Scaleway n'a **ni service de build ni service de déploiement** : la chaîne tourne dans **GitHub Actions** ou
**GitLab CI**, et pousse vers Scaleway.

```
git push ──> CI : tests ──> image ──> analyse ──> Container Registry ──> déploiement dev ──> promotion prod
                                                                           (Serverless, Kapsule)
```

## Organiser les environnements

| Environnement | Project | Déclenchement | Identité |
|---|---|---|---|
| dev | `boutique-dev` | chaque fusion | application `ci-dev` |
| prod | `boutique-prod` | étiquette ou validation manuelle | application `ci-prod` |

Une image se construit **une fois**, identifiée par le SHA du commit, puis se promeut.

## GitHub Actions

```yaml
name: livrer
on:
  push:
    branches: [main]

jobs:
  image:
    runs-on: ubuntu-latest
    env:
      IMAGE: rg.fr-par.scw.cloud/boutique/api:${{ github.sha }}
    steps:
      - uses: actions/checkout@v4
      - name: Tester
        run: make test
      - name: Se connecter au registre
        run: echo "${{ secrets.SCW_SECRET_KEY }}" | docker login rg.fr-par.scw.cloud/boutique -u nologin --password-stdin
      - name: Construire et pousser
        run: docker build -t "$IMAGE" . && docker push "$IMAGE"
      - uses: scaleway/action-scw@v0
        with:
          export-config: true
          access-key: ${{ secrets.SCW_ACCESS_KEY }}
          secret-key: ${{ secrets.SCW_SECRET_KEY }}
          default-project-id: ${{ secrets.SCW_PROJECT_ID }}
          default-organization-id: ${{ secrets.SCW_ORGANIZATION_ID }}
      - name: Déployer
        run: scw container container update ${{ vars.CONTAINER_ID }} image="$IMAGE" -w
```

## GitLab CI

```yaml
image:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  script:
    - echo "$SCW_SECRET_KEY" | docker login rg.fr-par.scw.cloud/boutique -u nologin --password-stdin
    - docker build -t rg.fr-par.scw.cloud/boutique/api:$CI_COMMIT_SHA .
    - docker push rg.fr-par.scw.cloud/boutique/api:$CI_COMMIT_SHA
```

Variables **masquées** et **protégées**, limitées aux branches de livraison.

## Actions officielles

| Action | Rôle |
|---|---|
| `scaleway/action-scw` | installer et configurer le CLI |
| `scaleway/action-scw-secret` | lire des secrets de Secret Manager |
| `scaleway/scaleway-containers-deploy` | déployer ou retirer un Serverless Container |

## Runners

Les runners hébergés suffisent en général. Pour atteindre un réseau privé, des builds lourds ou macOS : runner
auto-hébergé sur une [Instance](#instances), dans Kapsule, ou sur [Apple silicon](#apple-silicon).
