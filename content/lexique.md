---
title: Lexique
---

## Access key et secret key

Les deux parties d'une clé d'API : l'identifiant, et le secret affiché une seule fois. Voir [Authentifier un appel](#authentification).

## AGPL

Licence libre à réciprocité étendue à l'usage en réseau : Grafana et ses composants l'emploient. Voir [Cockpit](#cockpit).

## Application (IAM)

Identité non humaine qui porte les clés d'API d'un service ; équivalent d'un compte de service. Voir [IAM](#iam).

## AZ (zone de disponibilité)

Centre de données, ou groupe de centres, isolé à l'intérieur d'une région : `fr-par-1`, `fr-par-2`. Voir [L'API Scaleway](#api-rest).

## Bare metal

Serveur physique entier loué sans couche de virtualisation. Voir [Elastic Metal](#elastic-metal).

## CDC (Change Data Capture)

Capture des changements d'une base à partir de son journal, pour les rejouer ailleurs. Voir [CDC](#hors-catalogue-data).

## Cockpit

Service d'observabilité : Grafana, métriques, journaux et traces. Voir [Cockpit](#cockpit).

## Control plane

Composants d'un cluster Kubernetes qui le pilotent, exploités par Scaleway dans Kapsule. Voir [Kapsule](#kapsule).

## Dedibox

Gamme historique de serveurs dédiés, avec sa propre console. Voir [Dedibox](#dedibox).

## DEV1, GP1, PLAY2, PRO2, POP2

Préfixes des gammes d'Instances, qui disent le type de processeur et l'usage visé. Voir [Instances](#instances).

## External Secrets

Opérateur Kubernetes qui recopie des secrets d'un coffre externe dans le cluster. Voir [Déployer](#deployer).

## Flexible IP

Adresse IP publique indépendante de la machine, déplaçable de l'une à l'autre. Voir [IPAM](#ipam).

## GitOps

Déploiement où le cluster applique ce que décrit un dépôt git. Voir [Déployer](#deployer).

## JetStream

Couche de persistance de NATS : flux rejouables et consommateurs durables. Voir [NATS](#nats).

## Kapsule

Kubernetes managé, nœuds chez Scaleway. Voir [Kapsule](#kapsule).

## Kosmos

Kubernetes dont le control plane est chez Scaleway et les nœuds n'importe où. Voir [Kosmos](#kosmos).

## MCP (Model Context Protocol)

Protocole qui expose des outils et des données à un agent. Voir [Agents, outils et MCP](#hors-catalogue-ia).

## Model as a service

Modèle appelé par API et facturé au jeton, sans infrastructure à gérer. Voir [Generative APIs](#generative-apis).

## Multi-AZ

Réparti sur plusieurs zones d'une région, pour survivre à la perte de l'une d'elles. Voir [Object Storage](#object-storage).

## Object Lock

Verrou qui empêche de supprimer ou modifier un objet pendant une durée. Voir [Object Storage](#object-storage).

## One Zone - IA

Classe de stockage moins chère, conservée dans une seule zone, pour des données peu lues. Voir [Object Storage](#object-storage).

## Organization

Compte client, au sommet de la hiérarchie : facturation, membres, quotas. Voir [Organizations et Projects](#organisations-projets).

## Permission set

Ensemble de droits nommé, attribué par une policy. Voir [IAM](#iam).

## Policy

Règle IAM qui donne des permission sets à un principal sur un périmètre. Voir [IAM](#iam).

## Private Network

Réseau privé isolé à l'intérieur d'un VPC, auquel se raccordent les ressources. Voir [VPC](#vpc).

## Project

Regroupement de ressources à l'intérieur d'une Organization, périmètre des droits et des coûts. Voir [Organizations et Projects](#organisations-projets).

## RAG

Génération appuyée sur une recherche dans ses propres documents. Voir [RAG](#hors-catalogue-ia).

## Scratch storage

Disque NVMe local éphémère d'une Instance, effacé à l'arrêt. Voir [Local Storage](#local-storage).

## Slot de réplication

Position conservée par PostgreSQL pour un abonné, qui retient les journaux tant qu'ils ne sont pas lus. Voir [CDC](#hors-catalogue-data).

## SRN (Scaleway Resource Name)

Identifiant universel d'une ressource : `srn://produit.scw.eu/...`. Voir [L'API Scaleway](#api-rest).

## TEM

Transactional Email : envoi d'emails applicatifs par API ou SMTP. Voir [Transactional Email](#transactional-email).

## VPC

Réseau virtuel régional qui contient les Private Networks et leur routage. Voir [VPC](#vpc).
