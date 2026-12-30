---
title: Elastic Metal
subgroup: Bare metal
statut: GA
gcp: Bare Metal Solution (rapprochement partiel)
docs:
  Page produit: https://www.scaleway.com/en/elastic-metal/
  Documentation: https://www.scaleway.com/en/docs/elastic-metal/
  Comprendre Elastic Metal: https://www.scaleway.com/en/docs/elastic-metal/concepts/understanding-elastic-metal/
  FAQ: https://www.scaleway.com/en/docs/elastic-metal/faq/
  API: https://www.scaleway.com/en/developers/api/elastic-metal
  Tarifs: https://www.scaleway.com/en/pricing/elastic-metal/
---

## Ce que c'est

Serveurs physiques dédiés à la demande, **sans hyperviseur**, x86 ou RISC-V, intégrés au cloud (API, IAM, Projects, Private Networks, Cockpit). Livraison en quelques minutes, installation du système en moins d'une heure.

| Gamme | Profil |
|---|---|
| **Aluminium** | premier prix |
| **Beryllium** | production courante |
| **Lithium** | gros stockage local |
| **Iridium** | fortes charges |
| **Titanium** | GPU (L40S, RTX PRO 4500 et 6000 Blackwell, H100, AMD MI325X) |

- Régions Paris, Amsterdam, Varsovie ; les Titanium à `fr-par-2`.
- Systèmes Linux, Windows Server (licence mensuelle, en français), Proxmox VE et Proxmox Backup Server ; **cloud-init** ; partitionnement personnalisable.
- **Flexible IPs** IPv4 et IPv6 (jusqu'à 64 par serveur), déplaçables entre serveurs Elastic Metal seulement.
- **Accès distant** hors bande (KVM, gratuit, désactivé après deux jours d'inactivité).
- Débit public garanti au choix jusqu'à 25 Gbit/s, trafic illimité.
- **Pas de Block Storage** (annoncé comme prévu) : stockage sur les disques du serveur.
- Les disques sont effacés à la suppression.

### Facturation

À l'heure, ou au mois avec des frais d'engagement égaux à un mois. Le passage d'horaire à mensuel est possible une fois, pas l'inverse. Repères catalogue hors taxes, Paris :

| Offre | Matériel | Mensuel | Horaire |
|---|---|---|---|
| `EM-A116X-SSD` | Xeon 4 cœurs, 32 Go | 28 € | 0,077 € |
| `EM-A610R-NVMe` | Ryzen PRO 3600, 32 Go | 40 € | 0,11 € |
| `EM-B230E-NVMe` | EPYC 4345P, 64 Go | 120 € | 0,33 € |
| `EM-T220E-L40S` | 2 L40S, 256 Go | 1 500 € | |
| `EM-T620E-H100` | 2 H100, 512 Go | 3 500 € | |
| `EM-T830E-MI325X` | 8 AMD MI325X, 3 To | 19 700 € | |

## À quoi ça sert

- Performances stables et sans voisin, licences liées au matériel.
- Héberger sa propre virtualisation (Proxmox), des bases exigeantes, du stockage.
- Inférence ou entraînement sur GPU au mois, moins cher qu'à la demande.

**À éviter** pour une charge qui doit grandir et rétrécir souvent : préférer les [Instances](#instances). La redondance (RAID, grappe, sauvegardes) reste à votre charge.

## Piloter

- **CLI** : `scw baremetal` (`offer list`, `server create`, `server install`, `private-network add`, `server get-metrics`), `scw fip` pour les Flexible IPs.
- **Terraform** : `scaleway_baremetal_server`, `scaleway_flexible_ip`.
- **API** : Elastic Metal, zonale.

```bash
scw baremetal offer list zone=fr-par-2
```

## Venant de GCP

Google réserve sa Bare Metal Solution à des cas précis (Oracle) et propose des types `-metal` dans Compute Engine. Elastic Metal est ici un produit courant, à bas coût et en libre-service.

## Alternatives en logiciel libre

- **MAAS** (Canonical) : provisionnement de serveurs physiques.
- **OpenStack Ironic** : bare metal comme service.
- **Tinkerbell** : provisionnement pour Kubernetes (Apache 2.0).
