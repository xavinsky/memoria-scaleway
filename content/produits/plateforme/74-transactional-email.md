---
title: Transactional Email
subgroup: Intégration
aka: TEM
statut: GA
gcp: aucun
docs:
  Page produit: https://www.scaleway.com/en/transactional-email-tem/
  Documentation: https://www.scaleway.com/en/docs/transactional-email/
  FAQ: https://www.scaleway.com/en/docs/transactional-email/faq/
  Tarifs à partir du 1er janvier 2027: https://www.scaleway.com/en/transactional-email-tem/pricing-update-january-2027/
  API: https://www.scaleway.com/en/developers/api/transactional-email
---

## Ce que c'est

Envoi d'**emails transactionnels** (compte, commande, mot de passe) par **API** ou **SMTP**, à Paris. Le courrier commercial de masse est interdit.

- Domaine d'envoi vérifié : **SPF**, **DKIM**, DMARC ; enregistrement MX recommandé.
- Liste de blocage, webhooks, métriques dans [Cockpit](#cockpit).
- Domaine suspendu automatiquement si le taux de non-distribution est élevé.

| Formule | Inclus par mois | Abonnement | Par 1 000 emails en plus | IP dédiée | SLA |
|---|---|---|---|---|---|
| Essential | 300 par Organization | aucun | 0,40 € | non | aucun |
| Scale | 100 000 | 80 € | 0,35 € | oui | 99,9 % |

Prix HT applicables au 1er janvier 2027 (0,25 € et 0,20 € auparavant). Un Project en IP dédiée ne peut pas envoyer par les IP partagées.

### Quotas

Par email : 10 destinataires, 10 pièces jointes, 2 Mo par l'API (50 Mo en SMTP). Par mois : 10 000 emails, 50 000 après vérification de l'identité. 5 domaines par Organization.

Valeurs de la page des quotas, relevées sur demande.

## À quoi ça sert

Les notifications d'une application, sans exploiter de serveur SMTP.

**À éviter** pour des campagnes marketing, ou pour des boîtes aux lettres ([Mailbox](#mailbox)).

## Piloter

- **CLI** : `scw tem` (`domain`, `email`, `blocklists`).
- **Terraform** : `scaleway_tem_domain`, `scaleway_tem_domain_validation`, `scaleway_tem_webhook`.
- **API** : Transactional Email, régionale.

> [!TIP]
> Les ports 25 et 465 sont bloqués depuis Serverless, sauf vers les serveurs SMTP de ce service.

## Venant de GCP

Google n'a pas de service d'envoi d'emails ; on y utilise un tiers.

## Alternatives en logiciel libre

- **Postal** (MIT) : serveur d'envoi.
- **Postfix** : serveur SMTP.
