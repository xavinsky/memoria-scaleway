---
title: Choisir comment servir un modèle
docs:
  Understanding Generative APIs: https://www.scaleway.com/en/docs/generative-apis/concepts/understanding-generative-apis/
  Generative APIs FAQ: https://www.scaleway.com/en/docs/generative-apis/faq/
  Choosing the right GPU Instance type: https://www.scaleway.com/en/docs/gpu/reference-content/choosing-gpu-instance-type/
---

| Critère | [Generative APIs](#generative-apis) | [Dedicated Deployment](#generative-apis-dedicated) | vLLM auto-hébergé |
|---|---|---|---|
| Facturation | au jeton | au temps de GPU | au temps de GPU |
| Modèles | liste proposée | liste, et import Hugging Face (bêta) | n'importe lequel |
| Démarrage | immédiat | un déploiement | cluster ou Instance à monter |
| Débit | limité par des quotas | celui des GPU loués | celui des GPU loués |
| Réseau privé | non | oui | oui |
| Réglages du serveur | non | limités | complets |
| Exploitation | aucune | faible | à votre charge |

## Décider

1. **Le modèle voulu est-il au catalogue serverless ?** Commencer par là.
2. **Un modèle affiné ou absent du catalogue ?** Dédié.
3. **Les données ne doivent pas quitter un réseau privé ?** Dédié ou auto-hébergé.
4. **Les quotas serverless sont-ils trop bas** même après vérification du compte ? Batch pour le différé, dédié pour le
   temps réel.
5. **Besoin d'options fines** (décodage, lots, plusieurs modèles par GPU) ? vLLM sur [GPU](#gpu-instances).

## Seuil de rentabilité

Au serverless, `mistral-small-3.2-24b` coûte 0,15 € le million de jetons en entrée et 0,35 € en sortie. Avec trois
jetons d'entrée pour un de sortie, le mélange revient à 0,20 € le million.

| Déploiement dédié | Par mois (730 h) | Équivalent en jetons de ce modèle |
|---|---|---|
| L4 à 0,93 €/h | environ 680 € | 3,4 milliards |
| L40S à 1,72 €/h | environ 1 260 € | 6,3 milliards |
| H100 à 3,40 €/h | environ 2 480 € | 12 milliards |

Il faut écouler ce volume **et** que le GPU en soit capable : en dessous, le serverless est moins cher. Éteindre le
déploiement hors des heures utiles divise le seuil d'autant.

## Ce qui n'existe pas

Ni modèles propriétaires (Gemini, GPT, Claude) ni TPU : des modèles à poids ouverts sur GPU.
