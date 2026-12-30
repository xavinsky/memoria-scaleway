---
title: Sécurité de la chaîne
docs:
  Container Registry - Concepts: https://www.scaleway.com/en/docs/container-registry/concepts/
  Secret Manager - Concepts: https://www.scaleway.com/en/docs/secret-manager/concepts/
  How to create API keys: https://www.scaleway.com/en/docs/iam/credentials/create-api-keys/
---

Le [Container Registry](#container-registry) **n'analyse pas** les images et n'impose pas de signature : la chaîne le
fait.

```
commit ─> secrets ? ─> dépendances ─> construction ─> analyse de l'image ─> SBOM + signature ─> push ─> admission
```

| Contrôle | Outil libre | Bloquant sur |
|---|---|---|
| Secrets dans le dépôt | **Gitleaks** | tout secret |
| Dépendances et image | **Trivy**, **Grype** | failles critiques corrigibles |
| Inventaire (SBOM) | **Syft** | |
| Signature | **Cosign** | |
| Terraform et manifestes | **Checkov**, **Trivy** | ressources publiques non voulues |
| Admission dans Kubernetes | **Kyverno** | image non signée ou d'un autre registre |

```bash
trivy image --exit-code 1 --ignore-unfixed --severity HIGH,CRITICAL "$IMAGE"
syft "$IMAGE" -o spdx-json > sbom.json
cosign sign --key cosign.key "$IMAGE"
```

La clé de signature est un secret de CI ou de [Secret Manager](#secret-manager), jamais un fichier du dépôt.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: registre-autorise
spec:
  validationFailureAction: Enforce
  rules:
    - name: scaleway-seulement
      match:
        any:
          - resources: {kinds: [Pod], namespaces: [applications]}
      validate:
        message: "Images du registre de l'entreprise uniquement."
        pattern:
          spec:
            containers:
              - image: "rg.fr-par.scw.cloud/boutique/*"
```

## Hygiène

- Images de base minimales, reconstruites régulièrement même sans changement de code.
- Actions et images de CI épinglées par empreinte.
- Branches de livraison protégées, relecture obligatoire.
- Nettoyage du registre par un job planifié.
