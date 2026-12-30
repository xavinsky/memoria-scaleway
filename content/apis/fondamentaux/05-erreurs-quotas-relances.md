---
title: Erreurs, quotas et relances
docs:
  Scaleway account - Organization quotas: https://www.scaleway.com/en/docs/organizations-and-projects/organization/organization-quotas/
  Understanding common errors with Generative APIs: https://www.scaleway.com/en/docs/generative-apis/api-cli/understanding-errors/
  Référence d'API: https://www.scaleway.com/en/developers/api
---

## Codes HTTP

| Code | Sens | Que faire |
|---|---|---|
| 400 | requête invalide | lire `message` et les champs signalés |
| 401 | clé absente ou invalide | vérifier la clé et son expiration |
| 403 | droits insuffisants ou quota atteint | vérifier la policy [IAM](#iam), les quotas |
| 404 | ressource absente | vérifier la zone ou la région de l'URL |
| 429 | trop de requêtes | attendre puis relancer |
| 5xx | erreur côté Scaleway | relancer avec délai croissant |

En Python, les erreurs lèvent `ScalewayException` (avec `status_code`) ou `ValidationError`.

## Quotas

Appliqués par **Organization** et par produit, plus bas avant la vérification du compte. Ils se consultent dans la
console et s'augmentent sur demande.

## Relancer

Le SDK Python ne relance pas : envelopper les appels **idempotents** (lectures, suppressions).

```python
import random, time
from scaleway_core.api import ScalewayException

def avec_relances(appel, essais=5):
    for i in range(essais):
        try:
            return appel()
        except ScalewayException as e:
            if e.status_code not in (429, 500, 502, 503, 504) or i == essais - 1:
                raise
            time.sleep(min(30, 2 ** i) + random.random())
```

> [!WARNING]
> Ne pas relancer à l'aveugle une **création** : une réponse perdue ne veut pas dire que la ressource n'existe pas.
> Lister par nom avant de recommencer.
