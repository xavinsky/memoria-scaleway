---
title: Secrets et clés en code
docs:
  How to create secrets with Secret Manager: https://www.scaleway.com/en/docs/secret-manager/how-to/create-secret/
  Encrypting and decrypting data with a Key Manager data encryption key: https://www.scaleway.com/en/docs/key-manager/api-cli/encrypt-decrypt-data-with-km-dek/
  API secret-manager: https://www.scaleway.com/en/developers/api/secret-manager
  API key-manager: https://www.scaleway.com/en/developers/api/key-manager
  CLI scw keymanager: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/keymanager.md
---

## Lire un secret

```bash
curl -H "X-Auth-Token: $SCW_SECRET_KEY" \
  "https://api.scaleway.com/secret-manager/v1beta1/regions/fr-par/secrets/$SECRET_ID/versions/latest_enabled/access"
```

La réponse contient `data`, encodé en **base64**.

```python
import base64
from scaleway import Client
from scaleway.secret.v1beta1 import SecretV1Beta1API

api = SecretV1Beta1API(Client.from_config_file_and_env())
v = api.access_secret_version(secret_id=SECRET_ID, revision="latest_enabled", region="fr-par")
mot_de_passe = base64.b64decode(v.data).decode()
```

Lire le secret au démarrage et le garder en mémoire : chaque accès est facturé.

## Chiffrer avec Key Manager

Chiffrement enveloppe : demander une **clé de données**, chiffrer localement avec sa forme en clair, conserver la
forme chiffrée à côté des données, effacer le clair. Pour relire, faire déchiffrer la clé par
[Key Manager](#key-manager).

```bash
scw keymanager key generate-data-key KEY_ID
```
