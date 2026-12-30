---
title: Évaluation, sécurité et conformité
docs:
  Generative APIs FAQ: https://www.scaleway.com/en/docs/generative-apis/faq/
  Understanding Edge Services Web Application Firewall (WAF): https://www.scaleway.com/en/docs/edge-services/reference-content/understanding-waf/
---

## Évaluer

Sans jeu d'évaluation, on ne sait pas si un changement de modèle ou de consigne améliore ou dégrade.

1. Cinquante à quelques centaines de cas **réels**, avec la réponse attendue ou les critères.
2. Vérifications exactes d'abord (format, valeurs, présence de la source).
3. Note par un modèle juge ensuite, contrôlée sur un échantillon par une personne.
4. Qualité, latence et coût comparés ensemble, à chaque changement.

```yaml
# promptfoo : comparer deux modèles sur les mêmes cas
providers:
  - id: openai:chat:mistral-small-3.2-24b-instruct-2506
    config: {apiBaseUrl: "https://api.scaleway.ai/v1", apiKeyEnvar: SCW_SECRET_KEY}
  - id: openai:chat:gpt-oss-120b
    config: {apiBaseUrl: "https://api.scaleway.ai/v1", apiKeyEnvar: SCW_SECRET_KEY}
prompts: ["Réponds en une phrase : {{question}}"]
tests:
  - vars: {question: "Quel est le délai de retour ?"}
    assert:
      - {type: icontains, value: "30 jours"}
```

## Sécuriser

| Risque | Parade |
|---|---|
| Injection par un utilisateur ou un document | consignes séparées des données, outils à droits minimaux, confirmation des actions |
| Fuite entre utilisateurs | filtrer par droits **avant** la recherche |
| Secret divulgué | aucun secret dans la consigne |
| Sortie exécutée | jamais d'exécution directe ; échapper avant affichage |
| Abus et facture | authentification, limites de débit, budgets |

Aucun **filtre de contenu managé** n'est documenté : voir [ce qui manque en IA](#hors-catalogue-ia).

## Conformité

| Sujet | Point |
|---|---|
| Lieu | Generative APIs : inférence à Paris |
| Données | contenus non conservés par défaut et non utilisés pour l'entraînement |
| RGPD | base légale, minimisation, registre des traitements, droits des personnes |
| AI Act | informer qu'on parle à une IA, classer le niveau de risque, documenter |
| Licences | vérifier celle de chaque modèle |

Vérifier les conditions contractuelles en vigueur avant un traitement de données sensibles.

## Alternatives en logiciel libre

- **promptfoo** (MIT), **Ragas** (Apache 2.0), **DeepEval** (Apache 2.0).
- **Presidio** (MIT) : repérage de données personnelles.
