---
title: SDK Scaleway
subgroup: Outils
statut: GA
gcp: Cloud Client Libraries
docs:
  Référence des API: https://www.scaleway.com/en/developers/api/
  Python: https://github.com/scaleway/scaleway-sdk-python
  Go: https://github.com/scaleway/scaleway-sdk-go
  JavaScript: https://github.com/scaleway/scaleway-sdk-js
---

## Ce que c'est

Bibliothèques officielles libres pour appeler l'API : **Python** (annoncée en bêta par son dépôt, assez stable), **Go** et **JavaScript / TypeScript** (`@scaleway/sdk`). Elles lisent le même fichier de configuration que le [CLI](#cli-scw) et les variables `SCW_ACCESS_KEY`, `SCW_SECRET_KEY`.

```python
from scaleway import Client
from scaleway.instance.v1 import InstanceV1API

client = Client.from_config_file_and_env()
api = InstanceV1API(client)
print(api.list_servers(zone="fr-par-2").servers)
```

```typescript
import { createClient } from '@scaleway/sdk'
import { loadProfileFromConfigurationFile } from '@scaleway/configuration-loader'

const client = createClient(loadProfileFromConfigurationFile())
```

## À quoi ça sert

Automatiser Scaleway depuis une application.

> [!TIP]
> Les données passent par les protocoles standard, avec leurs bibliothèques : S3 pour [Object Storage](#object-storage), SQS pour [Queues](#queues), OpenAI pour [Generative APIs](#generative-apis), PostgreSQL pour les bases.

## Piloter

Installation : `pip install scaleway`, `go get github.com/scaleway/scaleway-sdk-go`, `npm install @scaleway/sdk`.

## Venant de GCP

Moins de langages couverts (pas de SDK officiel Java, C#, Ruby ou PHP). Pas d'*Application Default Credentials* attachées aux ressources : la clé est fournie par configuration.

## Alternatives en logiciel libre

Les SDK sont libres ; **boto3** couvre les services compatibles AWS.
