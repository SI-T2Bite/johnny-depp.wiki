## Contexte et Problématique

L'entreprise compte environ 100 personnes, chacune avec un poste de travail, ainsi qu’une dizaine de serveurs pour soutenir l’activité. Actuellement, toutes les installations et mises à jour des logiciels se font manuellement, ce qui devient de plus en plus compliqué à mesure que le parc informatique s'agrandit et devient plus diversifié. Le service informatique est constamment débordé, et le processus de déploiement et de mise à jour constitue une grosse charge de travail actuellement.

## Objectif

Cette analyse a pour but de trouver des solutions pour la gestion du parc informatique, en se concentrant principalement sur l'automatisation des déploiements sur les postes sous Windows dans une entreprise de taille moyenne.

L'objectif principal du projet est d’automatiser les mises à jour et les déploiements pour rendre les interventions sur le parc informatique plus simples et centralisées. L’idée est de trouver une solution qui facilite l’installation des logiciels de base, configure les postes et met à jour de façon automatisée.

## Infrastructure réseau

### Infrastructure idéale
![Infra_ideale](https://github.com/user-attachments/assets/c495345b-abe2-44eb-a6ae-9e18744de751)


Cette nouvelle infrastructure serait idéale pour une entreprise grandissante comme la nôtre. Cependant, au vu des restrictions, cela ne sera pas possible de mettre en place.

#### Informations
*Serveur de déploiement*
|Hostname|IP|Services|
|--------|--|--------|
|Deploy1|10.10.10.5|DHCP, MDT, WSUS|
|Deploy2|10.10.10.6|FOG project|

*Machine utilisateurs - Exemple*
|Hostname|IP|
|--------|--|
|Station1|10.10.20.100|
|Station2|10.10.20.101|
|...|...|
|StationX|10.10.20.200|

### Infrastructure réelle

![infra2](https://github.com/user-attachments/assets/a75e3dbf-ffcb-4a10-90eb-12059d9796cc)
![infra_cible](https://github.com/user-attachments/assets/ef26cff5-f544-42d6-8237-289314861d80)


Cette infrastructure n'est pas idéalement conçue. Elle ne répond pas aux critères de bonnes pratiques (séparation des réseaux, filtrage entre la zone serveurs et utilisateurs...). Elle sera déployée pour correspondre aux restrictions mises en place dans le cahier des charges.

#### Informations
*Serveur de déploiement*
|Hostname|IP|Services|
|--------|--|--------|
|Deploy1|10.10.10.5|DHCP, MDT, WSUS|
|Deploy2|10.10.10.6|FOG project|

*Machine utilisateurs - Exemple*
|Hostname|IP|
|--------|--|
|Station1|10.10.10.100|
|Station2|10.10.10.101|
|...|...|
|StationX|10.10.10.200|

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
  - **Support multiplateforme** : Compatible avec Windows, Linux et macOS.

- **Inconvénients** :
  - **Coût élevé** : Solution payante, souvent trop coûteuse pour des entreprises de taille moyenne.

### FOG Project

FOG Project est une solution open source gratuite, axée sur le clonage et le déploiement d'images système. Elle s’utilise via une interface web.

- **Avantages** :
  - **Gratuit** : Aucune licence requise, solution entièrement open source.
  - **Support multiplateforme** : Windows, Linux et macOS.

- **Inconvénients** :
  - **Fonctionnalités limitées pour les mises à jour continues** : Conçu principalement pour les installations initiales ; nécessite un complément comme WSUS pour la gestion continue des mises à jour.

## Estimation des Coûts (en CHF)

1. **Microsoft Deployment Toolkit (MDT) + WSUS**
   - **MDT** : Gratuit, inclus avec Windows Server.
   - **WSUS** : Gratuit, mais nécessite une licence Windows Server, qui coûte entre 1 000 CHF et 3 000 CHF selon la version choisie.
   - **Coût global estimé** : Si l’infrastructure Windows Server est déjà en place, cette solution ne génère pas de frais supplémentaires, à l'exception des coûts liés aux licences Windows Server.

2. **SCCM**
   - **Licence SCCM** : Le coût pour une licence SCCM pour 100 postes est compris entre 5 000 CHF et 15 000 CHF par an, selon les fonctionnalités choisies.
   - **Coût global estimé** : Entre 5 000 CHF et 15 000 CHF par an pour 100 postes.

3. **FOG Project**
   - **FOG Project** : solution open source

## Comparaison et Choix de la Solution

| Solution | Fonctionnalités principales              | Avantages                                   | Inconvénients                               |
|----------|------------------------------------------|---------------------------------------------|---------------------------------------------|
| **MDT**  | Déploiement d'images, automatisation     | Gratuit, intégré à AD, personnalisable     | Nécessite WSUS pour les mises à jour        |
| **SCCM** | Gestion complète du parc, mises à jour   | Solution complète, intégration AD poussée  | Coût élevé, complexe à configurer           |
| **FOG**  | Clonage d’images, interface web          | Gratuit, open source, intuitif             | Limité aux installations initiales          |

## Solution Retenue

Pour notre entreprise, nous avons choisi de combiner **Microsoft Deployment Toolkit (MDT)** avec **FOG Project** afin de répondre pleinement aux besoins en déploiement et gestion de postes.

- **MDT et WSUS** :
    - **MDT** sera utilisé pour déployer des images Windows personnalisée.
    - **WSUS** complétera MDT afin de garantir le suivi des mises à jours Windows.

- **FOG Project** :
    - **FOG** sera déployé en tant que solution complémentaire, particulièrement utile pour la gestion des postes non-Windows, comme Linux et macOS.
### Déploiement des Serveurs

Pour mettre en place cette solution, deux serveurs distincts seront installés afin de garantir la répartition des tâches et une fiabilité optimale :

- **Un serveur dédié à MDT et WSUS** : pour la gestion et le déploiement des postes Windows.
- **Un serveur dédié à FOG** : pour gérer les postes Linux et les scénarios où FOG est le plus adapté.

### Conclusion finale

En conclusion, nous déploieront deux solutions : MDT et FOG afin de répondre au mieux au besoin de l'entreprise.
1. **MDT & WSUS** offre une solution robuste qui peut être directement intégrée dans l'infrastructure existante. 
2. **FOG Project** offre une solution légère permettant de déployer des également des machines Linux.

Cela sera déployée sur le réseau existant actuel, sans modification. Nous pensons cependant qu'une mise à niveau du réseau en prenant compte des bonnes pratiques (utilisation de sous-réseau, filtrage réseau etc..) est nécessaire au vu de l'expension rapide de l'entrepise. Cela renforcera la situation la sécurité qui est un point majeur aujourd'hui.
