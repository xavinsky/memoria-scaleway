---
title: Generative APIs
subgroup: Modèles
statut: GA
gcp: Vertex AI (Model Garden, API de modèles)
docs:
  Page produit: https://www.scaleway.com/en/generative-apis/
  Documentation: https://www.scaleway.com/en/docs/generative-apis/
  Modèles disponibles: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/supported-models/
  Cycle de vie des modèles: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/model-lifecycle/
  Compatibilité OpenAI: https://www.scaleway.com/en/docs/generative-apis/api-cli/openai-compatibility/
  Limites: https://www.scaleway.com/en/docs/generative-apis/costs-and-limits/rate-limits/
  Confidentialité: https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/
  API: https://www.scaleway.com/en/developers/api/generative-apis
---

## Ce que c'est

Modèles **open weight** servis sans serveur, facturés au jeton, par une API **compatible OpenAI** (`https://api.scaleway.ai/v1`), hébergée à Paris. Texte, code, vision, OCR, audio, embeddings.

### Modèles et prix

Prix catalogue HT en temps réel, **par million de jetons** (entrée / sortie).

| Modèle | Statut | Prix |
|---|---|---|
| `qwen3.5-397b-a17b` | actif | 0,60 € / 3,60 € |
| `qwen3-235b-a22b-instruct-2507` | actif | 0,75 € / 2,25 € |
| `qwen3.6-35b-a3b` | actif | 0,25 € / 1,50 € |
| `llama-3.3-70b-instruct` | actif | 0,90 € / 0,90 € |
| `mistral-small-3.2-24b-instruct-2506` | actif | 0,15 € / 0,35 € |
| `gpt-oss-120b` | actif | 0,15 € / 0,60 € |
| `glm-5.3` | aperçu | 1,80 € / 5,50 € |
| `deepseek-v4.1-flash-1214` | aperçu | 0,60 € / 1,80 € |
| `mistral-medium-3.5-128b` | aperçu | 1,50 € / 7,50 € |
| `qwen3.8-27b` | aperçu | 0,60 € / 3,30 € |
| `gemma-4-26b-a4b-it` | aperçu | 0,25 € / 0,50 € |
| `qwen3-embedding-8b`, `bge-multilingual-gemma2` | actif | 0,10 € |
| `whisper-large-v3` | actif | 0,003 € par minute d'audio |

- **Batch** : moitié prix, fichier JSONL déposé dans un bucket, résultats dans le même bucket.
- Entrées en cache moins chères sur certains modèles.
- **Gratuit** : 1 000 000 de jetons.
- Fonctions : streaming, *function calling*, sorties structurées, vision, reranking, raisonnement, **Responses API** (recommandée avec `gpt-oss-120b` seulement).
- Les licences varient selon le modèle (Apache 2.0, MIT, licences propres).

### Cycle de vie

| Statut | Garantie |
|---|---|
| Aperçu | au moins 1 mois, préavis de retrait d'1 mois |
| Actif | au moins 8 mois, préavis de fin de vie de 3 mois |

### Limites et données

Quotas par Organization (jetons et requêtes par minute, en-têtes `x-ratelimit-*`), limites par Project et **budgets par utilisateur**. Politique de **non-conservation** par défaut : ni lecture ni entraînement sur les contenus ; en cas d'erreur grave, une requête peut être gardée deux semaines au plus. Métadonnées d'usage agrégées 6 mois.

## À quoi ça sert

Assistants, extraction, classification, RAG, agents de code (intégrations Claude Code, OpenCode, Cursor, Continue, n8n, Dify, LiteLLM).

**À éviter** quand il faut un modèle absent de la liste, un réseau privé ou une capacité réservée : [Dedicated Deployment](#generative-apis-dedicated).

> [!WARNING]
> Épingler le nom du modèle et suivre les dates de fin de vie : le catalogue change vite.

## Piloter

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.scaleway.ai/v1", api_key=SCW_SECRET_KEY)
r = client.chat.completions.create(
    model="mistral-small-3.2-24b-instruct-2506",
    messages=[{"role": "user", "content": "Bonjour"}],
)
print(r.choices[0].message.content)
```

Authentification par clé d'API [IAM](#iam).

## Venant de GCP

- Équivaut aux modèles servis par API de Vertex AI, limités ici aux **poids ouverts** : ni Gemini ni modèle propriétaire.
- Le SDK est celui d'OpenAI : changer l'URL de base et la clé.
- Pas de RAG managé, d'agents, de recherche vectorielle ni d'évaluation intégrés : les assembler avec [PostgreSQL](#postgresql-mysql) (`pgvector`) ou [OpenSearch](#opensearch).

## Alternatives en logiciel libre

- **vLLM** (Apache 2.0), **llama.cpp** (MIT), **Ollama** (MIT).
- **LiteLLM** : passerelle vers plusieurs fournisseurs (cœur MIT).
