---
title: Annotations
subgroup: Exploitation
statut: bêta
gcp: labels et tags
docs:
  Documentation: https://www.scaleway.com/en/docs/annotations/
  API: https://www.scaleway.com/en/developers/api/annotations
---

## Ce que c'est

Métadonnées **clé-valeur** communes à toute l'Organization, attachées aux ressources par leur [SRN](#api-rest).
Gratuit.

| Objet | Rôle |
|---|---|
| **Clé** | catégorie : `equipe`, `environnement`, `centre_de_cout` |
| **Valeur** | valeur autorisée d'une clé |
| **Liaison** | rattache une valeur à une ressource |

- Le dictionnaire est **géré** : on choisit parmi les valeurs créées.
- Une ressource porte **une seule valeur par clé**.
- Noms sans espace ni tiret : lettres, chiffres et `_` (clé de 128 caractères, valeur de 256).
- Permissions `AnnotationsFullAccess`, `AnnotationsReadOnly`, `AnnotationsBindingManager`.

> [!PREVERSION]
> Les usages de gouvernance, de suivi des coûts et d'empreinte environnementale sont annoncés pour 2027. Poser les
> conventions dès maintenant.

## À quoi ça sert

Inventorier et filtrer les ressources de plusieurs produits selon les mêmes critères.

**À éviter** pour l'étiquetage propre à un seul produit : les *tags* libres suffisent.

## Piloter

- **CLI** : `scw annotations key`, `value`, `binding`.
- **Terraform** : `scaleway_annotations_key`, `scaleway_annotations_value`, `scaleway_annotations_binding`.
- **API** : Annotations (`v1`).

## Venant de GCP

Les **tags** de Resource Manager en sont le plus proche (dictionnaire géré) ; les conditions IAM sur annotation ne sont
pas disponibles. Les *labels* libres correspondent aux *tags* de chaque produit.

## Alternatives en logiciel libre

- **NetBox** : inventaire avec champs personnalisés (Apache 2.0).
