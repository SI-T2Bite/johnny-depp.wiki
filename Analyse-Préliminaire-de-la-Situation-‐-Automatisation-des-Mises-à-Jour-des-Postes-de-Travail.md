## Contexte et Problématique

L'entreprise compte environ 100 personnes, chacune avec un poste de travail, ainsi qu’une dizaine de serveurs pour soutenir l’activité. Actuellement, toutes les installations et mises à jour des logiciels se font manuellement, ce qui devient de plus en plus compliqué à mesure que le parc informatique s'agrandit et devient plus diversifié. Les trois techniciens du service informatique sont constamment débordés, et cette méthode entraîne des erreurs fréquentes et des ralentissements.

L'objectif ici est d’automatiser les mises à jour et les déploiements pour rendre les interventions sur le parc informatique plus simples et centralisées. L’idée est de trouver une solution qui facilite l’installation des logiciels de base, configure les postes selon les besoins de chaque utilisateur et automatise les mises à jour de façon sécurisée.

## Objectif

Cette analyse a pour but de trouver des solutions pour la gestion du parc informatique, en se concentrant principalement sur l'automatisation des déploiements sur les postes sous Windows. On va donc s'intéresser à **Microsoft Deployment Toolkit (MDT)** comme solution principale et expliquer comment il peut être combiné avec **Windows Server Update Services (WSUS)** si on veut une gestion plus poussée des mises à jour.

## Infrastructure visée
### Infrastrucure idéale
![infra-suggeree](https://github.com/user-attachments/assets/55792efe-fd01-4b05-8196-c8467553bbb6)

Cette nouvelle infrastructure serait idéale pour une entreprise grandissante comme la notre. Cependant, au vu des restrictions, cela ne sera pas possible de mettre en place.

### Infrastructure réelle
![infra-cible](https://github.com/user-attachments/assets/9888150a-6693-421c-8525-3c7642435b33)

Cette infrastructure sera celle déployée.

## Analyse des Solutions

### Microsoft Deployment Toolkit (MDT)
MDT est un outil gratuit de Microsoft, conçu pour automatiser le déploiement des systèmes Windows. Il permet de créer des images personnalisées et de déployer des configurations sur les postes.

- **Avantages** :
  - **Gratuit** : Inclus avec Windows Server, sans coûts supplémentaires.
  - **Personnalisation** : Permet de configurer les installations pour chaque groupe d’utilisateurs.
  - **Intégration Active Directory** : Facilement intégré avec les politiques et groupes d'utilisateurs de l'entreprise.
  
- **Inconvénients** :
  - **Limité aux déploiements initiaux** : Conçu principalement pour les installations initiales et non pour les mises à jour continues.
  - **Nécessite WSUS pour les mises à jour** : Pour gérer les mises à jour en continu, il faut l'associer avec WSUS.
  - **Configuration complexe** : La mise en place de MDT et la création d'images personnalisées nécessitent un certain effort et expertise.

### SCCM (System Center Configuration Manager)
SCCM est une solution plus complète qui inclut non seulement le déploiement des images, mais aussi la gestion des mises à jour, des applications et des configurations.

- **Avantages** :
  - **Solution complète** : Gère le déploiement des images, des mises à jour et des logiciels.
  - **Automatisation** : Permet une gestion entièrement automatisée des systèmes.
  - **Support multiplateforme** : Compatible avec plusieurs systèmes d’exploitation et applications tierces.

- **Inconvénients** :
  - **Coût élevé** : Solution payante, souvent trop coûteuse pour des entreprises de taille moyenne.
  - **Complexité d’installation** : La mise en place de SCCM est complexe et demande un personnel qualifié pour la configuration et la maintenance.

### Ivanti Endpoint Manager
Ivanti Endpoint Manager est une autre solution payante qui combine déploiement d'images, gestion des mises à jour et des applications, avec un support multiplateforme (Windows et Linux).

- **Avantages** :
  - **Solution tout-en-un** : Permet de gérer aussi bien les déploiements que les mises à jour de sécurité et les applications.
  - **Support multiplateforme** : Compatible avec Windows et Linux, idéal pour les environnements mixtes.
  - **Automatisation** : Permet d'automatiser la gestion de parc et la mise à jour des systèmes.

- **Inconvénients** :
  - **Coût élevé** : Solution coûteuse, particulièrement pour une entreprise de taille moyenne.
  - **Configuration complexe** : Nécessite une expertise technique pour la mise en place et la gestion.

## Estimation des Coûts (en CHF)

1. **Microsoft Deployment Toolkit (MDT) + WSUS**
   - **MDT** : Gratuit, inclus avec Windows Server.
   - **WSUS** : Gratuit, mais nécessite une licence Windows Server, qui coûte entre 1 000 CHF et 3 000 CHF selon la version choisie.
   - **Coût global estimé** : Si l’infrastructure Windows Server est déjà en place, cette solution ne génère pas de frais supplémentaires, à l'exception des coûts liés aux licences Windows Server.

2. **SCCM**
   - **Licence SCCM** : Le coût pour une licence SCCM pour 100 postes est compris entre 5 000 CHF et 15 000 CHF par an, selon les fonctionnalités choisies.
   - **Coût global estimé** : Entre 1 000 CHF et 5 000 CHF par an pour 100 postes.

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

### Conclusion

La combinaison de **MDT** pour les déploiements et **WSUS** pour les mises à jour est la solution la plus adaptée à nos besoins car nous possèdons déjà une infrastructure (avec les licences) Windows Server. Elle a également été imposée par notre professeur.

Cependant, MDT n’est pas adapté pour gérer les machines Linux, il faudra donc procéder à une gestion manuelle pour ces machines si nécessaire.
