---
title: Generative APIs en code
docs:
  Using the Chat API: https://www.scaleway.com/en/docs/generative-apis/api-cli/using-chat-api/
  Using Embeddings API: https://www.scaleway.com/en/docs/generative-apis/api-cli/using-embeddings-api/
  How to use structured outputs: https://www.scaleway.com/en/docs/generative-apis/model-capabilities/use-structured-outputs/
  Understanding rate limits in Scaleway Generative APIs - Serverless: https://www.scaleway.com/en/docs/generative-apis/costs-and-limits/rate-limits/
---

[Generative APIs](#generative-apis) est compatible avec le SDK OpenAI. Seuls changent l'URL de base, la clé et le nom
du modèle.

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.scaleway.ai/v1", api_key=SCW_SECRET_KEY)
```

## Conversation en flux

```python
flux = client.chat.completions.create(
    model="mistral-small-3.2-24b-instruct-2506",
    messages=[{"role": "user", "content": "Explique le RAG en trois phrases."}],
    stream=True,
)
for morceau in flux:
    if morceau.choices:
        print(morceau.choices[0].delta.content or "", end="")
```

## Embeddings

```python
r = client.embeddings.create(model="bge-multilingual-gemma2", input=["premier texte", "second texte"])
vecteurs = [d.embedding for d in r.data]
```

## Sortie structurée

```python
r = client.chat.completions.create(
    model="mistral-small-3.2-24b-instruct-2506",
    messages=[{"role": "user", "content": "Extrais la ville : « Livrer à Lyon mardi »"}],
    response_format={"type": "json_schema", "json_schema": {
        "name": "adresse",
        "schema": {"type": "object", "properties": {"ville": {"type": "string"}}, "required": ["ville"]},
    }},
)
```

## Limites

Les en-têtes `x-ratelimit-remaining-requests` et `x-ratelimit-remaining-tokens` disent ce qu'il reste ; au-delà, la
réponse est `429`. Pour de gros volumes sans urgence, le **batch** coûte moitié prix.
