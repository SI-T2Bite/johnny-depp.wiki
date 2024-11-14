## Contexte et Problématique

L'entreprise compte environ 100 personnes, chacune avec un poste de travail, ainsi qu’une dizaine de serveurs pour soutenir l’activité. Actuellement, toutes les installations et mises à jour des logiciels se font manuellement, ce qui devient de plus en plus compliqué à mesure que le parc informatique s'agrandit et devient plus diversifié. Les trois techniciens du service informatique sont constamment débordés, et cette méthode entraîne des erreurs fréquentes et des ralentissements.

L'objectif ici est d’automatiser les mises à jour et les déploiements pour rendre les interventions sur le parc informatique plus simples et centralisées. L’idée est de trouver une solution qui facilite l’installation des logiciels de base, configure les postes selon les besoins de chaque utilisateur et automatise les mises à jour de façon sécurisée.

## Objectif

Cette analyse a pour but de trouver des solutions pour la gestion du parc informatique, en se concentrant principalement sur l'automatisation des déploiements sur les postes sous Windows. On va donc s'intéresser à **Microsoft Deployment Toolkit (MDT)** comme solution principale et expliquer comment il peut être combiné avec **Windows Server Update Services (WSUS)** si on veut une gestion plus poussée des mises à jour.

## Analyse des Solutions

### 1. Microsoft Deployment Toolkit (MDT)

**MDT** est un outil gratuit de Microsoft qui permet d’automatiser le déploiement des images Windows. Il permet de créer des images personnalisées pour chaque département, incluant les applications et configurations nécessaires, et de les déployer automatiquement sur tous les postes.

#### Fonctionnalités principales
- **Création et déploiement d'images personnalisées** : MDT permet de préparer des images avec les logiciels et paramètres spécifiques pour chaque groupe d'utilisateurs.
- **Automatisation des installations** : MDT peut installer le système d'exploitation et les logiciels de façon automatique, selon le profil de chaque utilisateur.
- **Compatibilité avec Active Directory (AD)** : MDT s'intègre avec AD pour appliquer les configurations et les politiques de groupes.

#### Avantages
- **Gratuit** : MDT est inclus avec Windows Server, ce qui évite des coûts supplémentaires.
- **Personnalisation du déploiement** : Il permet de configurer les installations selon les besoins de chaque département.
- **Intégration avec WSUS** : Si nécessaire, MDT peut être couplé avec WSUS pour gérer les mises à jour de sécurité de manière plus complète.

#### Inconvénients
- **Limité aux déploiements initiaux** : MDT est surtout utile pour les installations initiales, mais il n'est pas conçu pour gérer les mises à jour en continu.
- **Nécessite WSUS pour les mises à jour continues** : Si on veut gérer les mises à jour de façon continue, il faut utiliser WSUS en complément de MDT.
- **Complexité de configuration** : La configuration initiale de MDT demande un certain effort pour créer des images personnalisées et automatiser les installations.

### 2. System Center Configuration Manager (SCCM)

**SCCM** (System Center Configuration Manager) est une solution plus complète de Microsoft pour gérer les parcs informatiques. Elle inclut des fonctionnalités de déploiement d’images, de gestion des mises à jour et des applications, et permet de gérer à distance les postes.

#### Fonctionnalités principales
- **Gestion centralisée des mises à jour** : SCCM permet de déployer des correctifs pour Windows et d'autres applications à distance.
- **Déploiement d’images et gestion des applications** : Il peut déployer des images et des applications spécifiques selon les besoins des utilisateurs.
- **Automatisation et gestion à distance** : SCCM permet d’automatiser les installations et de gérer les configurations à distance, ce qui réduit la charge de travail pour l’équipe IT.

#### Avantages
- **Solution tout-en-un** : SCCM permet de gérer non seulement les déploiements, mais aussi les mises à jour et les applications, le tout en un seul endroit.
- **Intégration avec Active Directory (AD)** : SCCM s'intègre facilement avec AD pour appliquer les bonnes configurations et politiques.
- **Automatisation poussée** : L'outil permet une grande automatisation des tâches, ce qui allège considérablement la gestion des systèmes.

#### Inconvénients
- **Coût élevé** : SCCM est une solution payante, ce qui peut être un frein pour une petite entreprise comme la nôtre.
- **Mise en place complexe** : L’installation et la configuration de SCCM sont assez complexes, et demandent une expertise technique avancée.

### 3. Ivanti Endpoint Manager (anciennement LANDesk)

**Ivanti Endpoint Manager** est une solution complète pour gérer les parcs informatiques, y compris le déploiement d’images, la gestion des mises à jour et des applications pour Windows et d'autres plateformes.

#### Fonctionnalités principales
- **Gestion centralisée des mises à jour** : Ivanti permet de déployer les correctifs de sécurité sur les systèmes d'exploitation et les logiciels.
- **Déploiement d’images et de logiciels** : Ivanti peut déployer des images et des logiciels adaptés aux besoins des utilisateurs.
- **Automatisation des tâches** : L'outil permet d’automatiser les installations, les mises à jour et les configurations de sécurité.

#### Avantages
- **Solution complète** : Ivanti combine déploiement d'images et gestion des mises à jour, tout en étant très personnalisable.
- **Multiplateforme** : Compatible avec Windows et Linux, ce qui peut être utile pour gérer des postes non-Windows.
- **Automatisation poussée** : L'outil permet d’automatiser de nombreuses tâches, ce qui réduit la charge de travail pour l’équipe informatique.

#### Inconvénients
- **Coût élevé** : Ivanti est également une solution payante, et son prix peut être un obstacle pour les petites entreprises.
- **Complexité de mise en place** : La configuration initiale de l'outil est assez complexe et nécessite un certain niveau d’expertise.

## Estimation des Coûts (en CHF)

1. **Microsoft Deployment Toolkit (MDT) + WSUS**
   - **MDT** : Gratuit, inclus avec Windows Server.
   - **WSUS** : Gratuit, mais nécessite une licence Windows Server, qui coûte entre 1 000 CHF et 3 000 CHF selon la version choisie.
   - **Coût global estimé** : Si l’infrastructure Windows Server est déjà en place, cette solution ne génère pas de frais supplémentaires, à l'exception des coûts liés aux licences Windows Server.

2. **SCCM**
   - **Licence SCCM** : Le coût pour une licence SCCM pour 100 postes est compris entre 5 000 CHF et 15 000 CHF par an, selon les fonctionnalités choisies.
   - **Coût global estimé** : Entre 5 000 CHF et 15 000 CHF par an pour 100 postes.

3. **Ivanti Endpoint Manager**
   - **Licence Ivanti Endpoint Manager** : Le coût pour 100 postes est compris entre 15 000 CHF et 25 000 CHF par an, selon les options choisies.
   - **Coût global estimé** : Entre 15 000 CHF et 25 000 CHF par an pour 100 postes.

## Comparaison et Choix de la Solution

| Solution | Fonctionnalités principales | Avantages | Inconvénients |
|----------|-----------------------------|-----------|---------------|
| **MDT** | Déploiement d'images, automatisation | Gratuit, intégré à AD, personnalisable | Nécessite WSUS pour les mises à jour continues |
| **SCCM** | Gestion complète du parc, mises à jour, déploiement d'images | Solution complète, intégration AD poussée | Coût élevé, complexe à configurer |
| **Ivanti Endpoint Manager** | Gestion de parc tout-en-un | Complet, multiplateforme | Coût élevé, complexe à configurer |

### Solution retenue : **MDT en combinaison avec WSUS**

Pour notre entreprise, la solution la plus adaptée est **Microsoft Deployment Toolkit (MDT)** pour le déploiement des images et **WSUS** pour la gestion des mises à jour. Voici pourquoi :

- **MDT** permet de créer des images personnalisées adaptées aux besoins de chaque département, ce qui facilite le déploiement initial.
- **WSUS** peut être utilisé pour gérer les mises à jour de sécurité sur les postes une fois qu'ils sont déployés.
- **Compatibilité avec l’infrastructure actuelle** : MDT et WSUS s’intègrent parfaitement avec notre environnement Windows, ce qui rend leur mise en place plus simple et moins coûteuse.

### Conclusion et Recommandations

La combinaison de **MDT** pour les déploiements et **WSUS** pour les mises à jour est la solution la plus adaptée à nos besoins. Elle permet d’automatiser les tâches et de réduire la charge de travail des techniciens.

C’est une solution économique si l'infrastructure Windows Server est déjà en place. Les solutions comme **SCCM** ou **Ivanti** sont plus coûteuses et plus complexes à mettre en place.

MDT n’est pas adapté pour gérer les machines Linux, il faudra donc procéder à une gestion manuelle pour ces postes.
