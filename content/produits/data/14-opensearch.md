---
title: Cloud Essentials for OpenSearch
subgroup: Bases de données
statut: GA
gcp: aucun (Agent Search ou Elastic Cloud via la marketplace)
docs:
  Page produit: https://www.scaleway.com/en/cloud-essentials/
  Documentation: https://www.scaleway.com/en/docs/opensearch/
  Ressources partagées ou dédiées: https://www.scaleway.com/en/docs/opensearch/reference-content/shared-vs-dedicated-resources/
  API: https://www.scaleway.com/en/developers/api/cloud-essentials-for-opensearch
---

## Ce que c'est

**OpenSearch** managé : moteur distribué de recherche et d'analyse de documents JSON, avec **OpenSearch Dashboards** inclus. La gamme *Cloud Essentials* vise un service au périmètre volontairement réduit, simple à déployer.

- **Configurations** : *standalone* (un nœud, sans redondance, pour les tests) ou **haute disponibilité** sur plusieurs nœuds, avec mises à jour progressives.
- **Nœuds** à vCPU **partagés** (développement, charges tolérantes aux variations) ou **dédiés** (production). Stockage Block Storage par nœud.
- **Évolution** : nombre de nœuds, taille des disques et type de nœud augmentables sans interruption.
- **Réseau** : point d'accès public ou un Private Network par déploiement.
- **Région** : Paris.

### Facturation

Par nœud à l'heure, plus le stockage. Hors taxes, Paris :

| Type | Prix horaire par nœud |
|---|---|
| `SEARCHDB-SHARED-2C-8G` | 0,099 € |
| `SEARCHDB-SHARED-4C-16G` | 0,198 € |
| `SEARCHDB-DEDICATED2-2C-8G` | 0,133 € |
| `SEARCHDB-DEDICATED2-8C-32G` | 0,522 € |

Stockage Block 5K : 0,000136 € par Go et par heure.

## À quoi ça sert

- Recherche plein texte d'un site ou d'une application (facettes, tolérance aux fautes).
- Recherche vectorielle et hybride (k-NN d'OpenSearch) pour le RAG.
- Exploration de journaux applicatifs propres à l'entreprise.

**À éviter** pour les journaux de la plateforme, déjà pris en charge par [Cockpit](#cockpit) ; pour l'analytique SQL, voir [ClickHouse](#data-warehouse) ; pour quelques millions de vecteurs à côté de données relationnelles, [pgvector](#postgresql-mysql) suffit.

## Piloter

- **CLI** : `scw searchdb` (`deployment create|upgrade`, `user`, `endpoint`, `node-types list`, `versions list`).
- **Terraform** : `scaleway_opensearch_deployment`, `scaleway_opensearch_user`.
- **API** : Cloud Essentials for OpenSearch (version alpha). Les données se manipulent par l'API REST d'OpenSearch.

```python
from opensearchpy import OpenSearch

client = OpenSearch("https://USER:PASSWORD@HOST:9200", verify_certs=True)
client.index(index="articles", body={"titre": "Bonjour"}, refresh=True)
print(client.search(index="articles", body={"query": {"match": {"titre": "bonjour"}}}))
```

## Venant de GCP

Google ne propose pas d'OpenSearch managé. Selon le besoin : Agent Search (ex-Vertex AI Search) pour la recherche clé en main, Vector Search pour les vecteurs. Ici on obtient le moteur, à indexer et à régler soi-même.

## Alternatives en logiciel libre

- **OpenSearch** : le moteur, sous Apache 2.0, à exploiter soi-même.
- **Meilisearch** : recherche plein texte simple à mettre en œuvre.
- **Typesense** : recherche tolérante aux fautes, à faible latence.
- **Qdrant** : base vectorielle dédiée.
