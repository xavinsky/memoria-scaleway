---
title: Mailbox
subgroup: Hébergement
statut: bêta privée
gcp: aucun (Google Workspace est hors de GCP)
docs:
  Documentation: https://www.scaleway.com/en/docs/mailbox/
  FAQ: https://www.scaleway.com/en/docs/mailbox/faq/
---

## Ce que c'est

Messagerie professionnelle sur son **propre domaine** : IMAP, SMTP, calendriers (**CalDAV**) et contacts (**CardDAV**).

- **20 Go** par boîte (mails, pièces jointes, dossiers).
- Pendant la bêta : 20 boîtes par Project, 5 alias par boîte.
- Enregistrements DNS (MX et suivants) à configurer selon l'hébergeur du domaine.

## À quoi ça sert

Les boîtes d'une petite structure, hébergées avec le reste.

**À éviter** pour les envois automatiques ([Transactional Email](#transactional-email)) et les campagnes.

## Piloter

Console et clients de messagerie standard.

## Venant de GCP

Sans équivalent dans GCP.

## Alternatives en logiciel libre

- **Stalwart** (cœur AGPL) ou **Postfix** avec **Dovecot**.
