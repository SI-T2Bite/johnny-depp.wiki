## Contexte et Problématique

L'entreprise compte environ 100 personnes, chacune avec un poste de travail, ainsi qu’une dizaine de serveurs pour soutenir l’activité. Actuellement, toutes les installations et mises à jour des logiciels se font manuellement, ce qui devient de plus en plus compliqué à mesure que le parc informatique s'agrandit et devient plus diversifié. Le service informatique est constamment débordé, et le processus de déploiement et de mise à jour constitue une grosse charge de travail actuellement.

## Objectif

Cette analyse a pour but de trouver des solutions pour la gestion du parc informatique, en se concentrant principalement sur l'automatisation des déploiements sur les postes sous Windows dans une entreprise de taille moyenne.

L'objectif principal du projet est d’automatiser les mises à jour et les déploiements pour rendre les interventions sur le parc informatique plus simples et centralisées. L’idée est de trouver une solution qui facilite l’installation des logiciels de base, configure les postes et met à jour de façon automatisée.

## Infrastructure visée

### Infrastructure idéale

![infra-suggeree](https://github.com/user-attachments/assets/55792efe-fd01-4b05-8196-c8467553bbb6)

Cette nouvelle infrastructure serait idéale pour une entreprise grandissante comme la nôtre. Cependant, au vu des restrictions, cela ne sera pas possible de mettre en place.

### Infrastructure réelle

![infra-cible](https://github.com/user-attachments/assets/9888150a-6693-421c-8525-3c7642435b33)

Cette infrastructure n'est pas idéalement conçue. Elle ne répond pas aux critères de bonnes pratiques (séparation des réseaux, filtrage entre la zone serveurs et utilisateurs...). Elle sera déployée pour correspondre aux restrictions mises en place dans le cahier des charges.

## Analyse des Solutions

### Microsoft Deployment Toolkit (MDT)

MDT est un outil gratuit de Microsoft, conçu pour automatiser le déploiement des systèmes Windows. Il permet de créer des images personnalisées et de déployer des configurations sur les postes.

- **Avantages** :
  - **Gratuit** : Inclus avec Windows Server, sans coûts supplémentaires dans notre cas.
  - **Intégration Active Directory** : Facilement intégré avec les politiques et groupes d'utilisateurs de l'entreprise.

- **Inconvénients** :
  - **Limité aux déploiements initiaux** : Conçu principalement pour les installations initiales et non pour les mises à jour continues.
  - **Nécessite WSUS pour les mises à jour** : Pour gérer les mises à jour en continu, il faut l'associer avec WSUS.
  - **Configuration complexe** : La mise en place de MDT et la création d'images personnalisées nécessitent un certain effort.

### SCCM (System Center Configuration Manager) - maintenant appelé MECM (Microsoft Endpoint Configuration Manager)

SCCM est une solution plus complète qui inclut non seulement le déploiement des images, mais aussi la gestion des mises à jour, des applications et des configurations.

- **Avantages** :
  - **Solution complète** : Gère le déploiement des images, des mises à jour et des logiciels.
  - **Automatisation** : Permet une gestion avancée et automatisée des tâches courantes.
  - **Support multiplateforme** : Compatible avec Windows, Linux et macOS.

- **Inconvénients** :
  - **Coût élevé** : Solution payante, souvent trop coûteuse pour des entreprises de taille moyenne.
  - **Complexité d’installation** : Nécessite une bonne gestion de l'outil et une documentation rigoureuse.

### FOG Project

FOG Project est une solution open source gratuite, axée sur le clonage et le déploiement d'images système. Elle est particulièrement adaptée aux réseaux locaux et s’utilise via une interface web.

- **Avantages** :
  - **Gratuit** : Aucune licence requise, solution entièrement open source.
  - **Interface web intuitive** : Facilite l’utilisation et le suivi des déploiements.
  - **Support multiplateforme** : Compatible avec Windows, Linux et macOS.

- **Inconvénients** :
  - **Fonctionnalités limitées pour les mises à jour continues** : Conçu principalement pour les installations initiales ; nécessite un complément comme WSUS pour la gestion continue des mises à jour.
  - **Dépendance au réseau local** : Fonctionne principalement dans des environnements locaux, moins adapté aux déploiements distants.
  - **Bande passante réseau** : Les déploiements en masse peuvent saturer le réseau.

## Estimation des Coûts (en CHF)

1. **Microsoft Deployment Toolkit (MDT) + WSUS**
   - **MDT** : Gratuit, inclus avec Windows Server.
   - **WSUS** : Gratuit, mais nécessite une licence Windows Server, qui coûte entre 1 000 CHF et 3 000 CHF selon la version choisie.
   - **Coût global estimé** : Si l’infrastructure Windows Server est déjà en place, cette solution ne génère pas de frais supplémentaires, à l'exception des coûts liés aux licences Windows Server.

2. **SCCM**
   - **Licence SCCM** : Le coût pour une licence SCCM pour 100 postes est compris entre 5 000 CHF et 15 000 CHF par an, selon les fonctionnalités choisies.
   - **Coût global estimé** : Entre 5 000 CHF et 15 000 CHF par an pour 100 postes.

3. **FOG Project**
   - **FOG Project** : Gratuit, solution open source.
   - **Coût global estimé** : Nécessite un serveur dédié, avec un coût matériel estimé entre 1 000 CHF et 2 000 CHF.

## Comparaison et Choix de la Solution

| Solution | Fonctionnalités principales              | Avantages                                   | Inconvénients                               |
|----------|------------------------------------------|---------------------------------------------|---------------------------------------------|
| **MDT**  | Déploiement d'images, automatisation     | Gratuit, intégré à AD, personnalisable     | Nécessite WSUS pour les mises à jour        |
| **SCCM** | Gestion complète du parc, mises à jour   | Solution complète, intégration AD poussée  | Coût élevé, complexe à configurer           |
| **FOG**  | Clonage d’images, interface web          | Gratuit, open source, intuitif             | Limité aux installations initiales          |

## Solution retenue : **MDT et FOG Project**

Pour notre entreprise, la combinaison de **Microsoft Deployment Toolkit (MDT)** et **FOG Project** est retenue pour répondre à nos besoins en matière de déploiement et de gestion des postes. 

- **MDT et WSUS** : 
  - **MDT** sera utilisé pour déployer des images Windows personnalisées, adaptées aux besoins spécifiques de chaque département.
  - **WSUS** prendra en charge la gestion des mises à jour continues, garantissant la sécurité des postes après leur déploiement.

- **FOG Project** : 
  - FOG sera déployé comme solution complémentaire pour gérer les postes non-Windows (Linux et macOS) et fournir une alternative simplifiée pour certains déploiements nécessitant un outil léger et rapide. 
  - Sa nature open source et son interface web intuitive en font un choix adapté pour la gestion des postes dans des scénarios spécifiques.

Deux serveurs distincts seront mis en place pour garantir la fiabilité et la spécialisation des tâches : 
- Un serveur dédié à MDT et WSUS pour la gestion du parc Windows.
- Un serveur dédié à FOG pour la prise en charge des postes Linux et des scénarios où FOG est mieux adapté.

### Conclusion finale

En conclusion, nous déploieront deux solutions : MDT et FOG afin de répondre au mieux au besoin de l'entreprise.
1. **MDT & WSUS** offre une solution robuste qui peut être directement intégrée dans l'infrastructure existante. 
2. **FOG Project** offre une solution légère permettant de déployer des également des machines Linux.
