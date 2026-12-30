---
title: Domains and DNS
subgroup: Réseau
statut: GA
gcp: Cloud DNS et Cloud Domains
docs:
  Documentation: https://www.scaleway.com/en/docs/domains-and-dns/
  Comprendre le service: https://www.scaleway.com/en/docs/domains-and-dns/reference-content/understanding-domains-and-dns/
---

## Ce que c'est

Enregistrement de **noms de domaine** et hébergement de **zones DNS**.

- Achat, renouvellement (automatique au choix), transfert, verrouillage, changement de titulaire.
- Domaines externes rattachés pour gérer leur DNS chez Scaleway.
- Zones et sous-zones, enregistrements, import et export, **versions** restaurables des zones.
- **DNSSEC** pour les domaines enregistrés chez Scaleway.
- Prix d'un nom selon l'extension, à l'année.

Le DNS **interne** des Private Networks est décrit dans [VPC](#vpc).

### Quotas

100 zones, 1 000 enregistrements par zone, 10 domaines externes.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Publier les services d'un Project et gérer leurs enregistrements par code.

## Piloter

- **CLI** : `scw dns` (zones, enregistrements, versions) et `scw domain` (domaines, contacts).
- **Terraform** : `scaleway_domain_zone`, `scaleway_domain_record`, `scaleway_domain_registration`.
- **API** : Domains and DNS, globale.

```bash
scw dns record add example.com name=www type=A data=203.0.113.10
```

## Venant de GCP

Couvre **Cloud DNS** pour les zones publiques et l'achat de domaines. Les zones privées se limitent aux noms automatiques en `.internal`.

## Alternatives en logiciel libre

- **PowerDNS** (GPL), **Knot DNS** (GPL), **CoreDNS** (Apache 2.0).
