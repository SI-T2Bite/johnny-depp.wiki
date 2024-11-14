## Contexte et Problématique

L'entreprise emploie environ 100 personnes qui utilisent chacun un poste de travail, avec une dizaine de serveurs en soutien. Actuellement, toutes les installations et mises à jour des logiciels se font manuellement, ce qui devient vraiment long et compliqué à gérer avec la taille du parc informatique qui grandit et se diversifie. Les trois techniciens du département informatique sont débordés, et cette façon de faire cause de plus en plus d’erreurs et de ralentissements.

L'idée est donc d'automatiser les mises à jour et les déploiements pour simplifier et centraliser les interventions sur le parc informatique. On veut trouver une solution qui facilite le déploiement des logiciels de base, qui configure les postes en fonction des besoins des utilisateurs et qui automatise les mises à jour de manière sécurisée.

## Objectif

Cette analyse a pour but de repérer des solutions de gestion du parc informatique pour les postes sous Windows, en mettant l'accent sur l'automatisation des déploiements. On va donc se concentrer sur **Microsoft Deployment Toolkit (MDT)**, qui sera la solution principale, tout en expliquant qu’il est possible de le combiner avec **Windows Server Update Services (WSUS)** si jamais on a besoin d’une gestion plus avancée des mises à jour Microsoft.

## Analyse des Solutions

### 1. Microsoft Deployment Toolkit (MDT)

**MDT** est un outil gratuit de Microsoft pour automatiser le déploiement d'images Windows. Il permet de créer des images systèmes adaptées pour chaque département, avec toutes les applications et configurations nécessaires, et de déployer le tout automatiquement sur les postes.

#### Fonctionnalités principales
- **Création et déploiement d'images personnalisées** : MDT permet de préparer des images avec les logiciels et paramètres spécifiques pour chaque groupe d’utilisateurs.
- **Automatisation des installations** : MDT peut installer le système d'exploitation et les logiciels de façon automatique selon les profils des utilisateurs.
- **Compatibilité Active Directory (AD)** : MDT s’intègre avec l'AD pour appliquer les configurations et politiques de groupes.

#### Avantages
- **Gratuit** : MDT est inclus avec Windows Server, donc pas de frais supplémentaires.
- **Déploiement personnalisé** : Permet de configurer les installations pour chaque département.
- **Intégration avec WSUS** : Si besoin, MDT peut fonctionner avec WSUS pour appliquer les mises à jour Microsoft après le déploiement.

#### Inconvénients et limites
- **Limité aux déploiements initiaux** : MDT est surtout fait pour les installations initiales et pas pour gérer les mises à jour continues.
- **Nécessite WSUS pour les mises à jour continues** : Pour une gestion continue des correctifs, il faut associer MDT avec WSUS.
- **Complexité de configuration** : MDT demande un certain effort de configuration pour créer les images adaptées et automatiser correctement les installations.

### 2. Symantec Ghost Solution Suite

**Symantec Ghost Solution Suite** est un autre outil de déploiement qui est utile pour cloner les systèmes, gérer les images, et déployer les applications sur plusieurs postes.

#### Fonctionnalités principales
- **Clonage et déploiement d'images** : Permet de créer des images système et de déployer rapidement des postes standardisés.
- **Gestion à distance** : Les installations et mises à jour peuvent être gérées à distance.
- **Multiplateforme** : Ghost fonctionne sur Windows et Linux.

#### Avantages
- **Déploiement rapide de postes standardisés** : Ghost permet de déployer des configurations homogènes rapidement.
- **Compatibilité multiplateforme** : Fonctionne sur Windows et Linux, ce qui peut être utile pour gérer les postes de développement non Windows.
- **Interface simple** : Son interface est intuitive, ce qui rend l’utilisation assez facile.

#### Inconvénients et limites
- **Coût** : Ghost est une solution payante, ce qui pourrait être un obstacle pour l'entreprise.
- **Pas de gestion des mises à jour** : Contrairement à un MDT associé avec WSUS, Ghost ne gère pas les mises à jour Microsoft.

### 3. Ivanti Endpoint Manager (anciennement LANDesk Management Suite)

**Ivanti Endpoint Manager** est une solution complète pour gérer les parcs informatiques, incluant le déploiement d’images, la gestion des applications et des mises à jour pour Windows et d'autres plateformes.

#### Fonctionnalités principales
- **Gestion centralisée des mises à jour** : Ivanti permet de déployer les correctifs de sécurité sur les systèmes d'exploitation et les logiciels.
- **Déploiement d’images et de logiciels** : Peut déployer des images et des applications spécifiques en fonction des besoins des utilisateurs.
- **Automatisation des tâches** : L'outil permet de planifier et automatiser les installations, mises à jour et configurations de sécurité.

#### Avantages
- **Solution complète** : Combine déploiement d'images et gestion des mises à jour en un seul outil.
- **Multiplateforme** : Compatible avec Windows et Linux, et peut gérer de nombreux logiciels tiers.
- **Personnalisation et automatisation** : Très personnalisable, ce qui permet de gérer finement les déploiements et de réduire la charge de travail pour l’équipe IT.

#### Inconvénients et limites
- **Coût élevé** : Ivanti est assez cher, ce qui peut être un frein pour une petite entreprise.
- **Complexité de mise en place** : Sa configuration initiale est compliquée et demande des compétences avancées.

## Estimation des Coûts (en CHF)

1. **Microsoft Deployment Toolkit (MDT) + WSUS**
   - **MDT** : Gratuit, inclus avec Windows Server. Aucun coût supplémentaire pour l'outil lui-même.
   - **WSUS** : Gratuit, inclus avec Windows Server. Cependant, il vous faudra une licence Windows Server, dont le coût varie en fonction de la version choisie (Standard, Datacenter). 
   - **Coût global estimé** : Si vous avez déjà un serveur Windows, les outils sont gratuits. Seuls les coûts de licences Windows Server et de matériel sont à prévoir. Le prix des licences Windows Server varie entre 1 000 CHF et 3 000 CHF selon la version et la taille de l'entreprise.

2. **Symantec Ghost Solution Suite**
   - **Licence de Ghost** : Symantec Ghost est une solution payante. Pour un parc d'environ 100 postes, le coût moyen se situe entre 2 000 CHF et 5 000 CHF par an pour la licence et le support.
   - **Coût global estimé** : Entre 2 000 CHF et 5 000 CHF par an, selon le contrat de licence choisi.

3. **Ivanti Endpoint Manager**
   - **Licence d'Ivanti Endpoint Manager** : Le coût dépend du nombre d'appareils et des fonctionnalités demandées. Pour 100 postes, les prix varient entre 15 000 CHF et 25 000 CHF par an, selon les options choisies.
   - **Coût global estimé** : Entre 15 000 CHF et 25 000 CHF par an pour 100 postes.

Les prix sont approximatifs et peuvent varier en fonction des contrats et des options choisies.


## Comparaison et Choix de la Solution

| Solution | Fonctionnalités principales | Avantages | Inconvénients |
|----------|-----------------------------|-----------|---------------|
| **MDT** | Déploiement d'images, automatisation | Gratuit, intégré à AD, personnalisable | Nécessite WSUS pour les mises à jour continues |
| **Symantec Ghost** | Déploiement d'images, clonage de système | Rapide, multiplateforme | Payant, pas de gestion des mises à jour Microsoft |
| **Ivanti Endpoint Manager** | Gestion de parc tout-en-un | Complet, multiplateforme | Coût élevé, complexe à configurer |

### Solution retenue : **MDT en combinaison avec WSUS**

Pour notre entreprise, le meilleur choix est de partir avec **Microsoft Deployment Toolkit (MDT)** pour le déploiement des images, et d'envisager **WSUS** en complément pour la gestion des mises à jour si besoin. Voici pourquoi :

- **MDT** permet de créer des images systèmes adaptées aux besoins de chaque département, ce qui facilite et standardise les installations initiales.
- **WSUS** peut être utilisé pour automatiser les mises à jour de sécurité sur les postes après leur installation, rendant la solution plus complète.
- **Intégration avec notre architecture actuelle** : MDT et WSUS s’intègrent bien avec l'environnement Windows, ce qui minimise les coûts et la complexité d’implémentation.

### Conclusion et Recommandations
La combinaison de **MDT** pour les déploiements et **WSUS** pour les mises à jour est la solution la plus adaptée à l'entreprise. Elle permet d'automatiser les tâches, réduisant la charge de travail des techniciens.

C'est une solution économique si l'infrastructure Windows Server est déjà en place. Les solutions comme **Symantec Ghost** ou **Ivanti** sont plus coûteuses.

MDT n'offre pas de support pour Linux.

