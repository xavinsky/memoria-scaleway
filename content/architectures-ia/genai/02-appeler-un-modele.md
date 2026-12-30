---
title: Appeler un modèle en production
docs:
  Generative APIs supported models: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/supported-models/
  Understanding rate limits in Scaleway Generative APIs - Serverless: https://www.scaleway.com/en/docs/generative-apis/costs-and-limits/rate-limits/
  Understanding common errors with Generative APIs: https://www.scaleway.com/en/docs/generative-apis/api-cli/understanding-errors/
  Understand Generative APIs model lifecycle: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/model-lifecycle/
---

La syntaxe est dans [Generative APIs en code](#generative-apis-code). Ici, ce qui fait tenir l'appel en production.

## Choisir le modèle

1. Lister les besoins : langue, longueur de contexte, image ou son, appel d'outils, licence.
2. Essayer deux ou trois tailles sur un **jeu d'exemples représentatif**.
3. Garder le plus petit qui passe.

| Statut du modèle | Engagement |
|---|---|
| Actif | pris en charge 8 mois au moins, préavis de 3 mois avant retrait |
| Aperçu | 1 mois au moins, préavis d'1 mois, sans SLA |

À la fin de vie, les requêtes peuvent être **redirigées** vers un autre modèle : la réponse change sans erreur. Surveiller
les annonces et garder le jeu d'exemples pour valider le successeur.

## Client robuste

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.scaleway.ai/v1",
    api_key=os.environ["SCW_SECRET_KEY"],
    timeout=60,
    max_retries=4,          # relances avec délai croissant sur 429 et 5xx
)
MODELE = os.environ.get("MODELE", "mistral-small-3.2-24b-instruct-2506")
```

## Sorties fiables

```python
import json
from pydantic import BaseModel

class Ticket(BaseModel):
    categorie: str
    urgence: int

r = client.chat.completions.create(
    model=MODELE, temperature=0,
    messages=[{"role": "system", "content": "Classe le message."},
              {"role": "user", "content": message}],
    response_format={"type": "json_schema", "json_schema": {"name": "ticket", "schema": Ticket.model_json_schema()}},
)
ticket = Ticket.model_validate(json.loads(r.choices[0].message.content))
```

Valider côté application même avec un schéma, et prévoir le cas d'échec.

## Maîtriser coût et débit

| Niveau | Réglage |
|---|---|
| Organization | quotas de jetons et de requêtes par minute, fixés par Scaleway |
| Project | limite de débit par modèle |
| Utilisateur ou clé | budget par jour ou par mois |

- **Batch** pour le différé : fichier JSONL dans un bucket, moitié prix, sans limite de débit.
- Consignes courtes, contexte utile seulement, `max_tokens` fixé.
- Un Project par application pour suivre la dépense.

## Observer

Journaliser modèle, jetons en entrée et en sortie, latence, code d'erreur. Ne pas journaliser le contenu sans base légale
et durée de conservation.
