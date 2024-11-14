## Contexte et Problématique

L'entreprise emploie environ 100 personnes, qui utilisent une centaine de postes de travail, accompagnés d'une dizaine de serveurs. Actuellement, les installations et mises à jour logicielles sont effectuées manuellement, ce qui s’avère de plus en plus chronophage à mesure que le parc informatique grandit et se diversifie. Le département informatique, composé de trois techniciens, se retrouve surchargé par cette méthode, source d’erreurs et de ralentissements.

Il est donc crucial d’automatiser la gestion des mises à jour et des déploiements afin de centraliser et simplifier les interventions sur le parc informatique. L’objectif est d’identifier une solution efficace pour déployer les applications de base, configurer les postes selon les besoins des utilisateurs, et automatiser les mises à jour de façon sécurisée.

## Objectif

Cette analyse vise à identifier les solutions de gestion de parc informatique pour les environnements Windows, en se concentrant sur l’automatisation des déploiements logiciels. Nous présenterons **Microsoft Deployment Toolkit (MDT)**, qui sera au cœur de notre solution, en mentionnant l'option d'utiliser **Windows Server Update Services (WSUS)** en complément si un support pour les mises à jour Microsoft s’avère nécessaire.

## Analyse des Solutions

### 1. Microsoft Deployment Toolkit (MDT)

**MDT** est un outil gratuit de Microsoft permettant le déploiement automatisé d’images systèmes Windows. Il facilite la création d'images système personnalisées pour chaque département et offre une solution d’automatisation pour l’installation initiale des logiciels nécessaires.

#### Fonctionnalités principales
- **Création et déploiement d'images personnalisées** : MDT permet de créer des images préconfigurées avec les applications et les paramètres requis pour chaque groupe d’utilisateurs.
- **Automatisation des déploiements** : MDT peut automatiser l'installation de systèmes d'exploitation et de logiciels sur des postes en fonction des profils des utilisateurs.
- **Compatibilité Active Directory (AD)** : MDT peut être intégré à AD pour appliquer les politiques et les configurations de groupe.

#### Avantages
- **Solution gratuite** : MDT est inclus avec les licences Windows Server, évitant des coûts supplémentaires.
- **Déploiement personnalisé** : Permet d'adapter les configurations aux besoins spécifiques des différents départements.
- **Intégration avec WSUS** : Bien que MDT ne gère pas les mises à jour logicielles, il peut être associé à WSUS pour automatiser l'application des correctifs après le déploiement.

#### Inconvénients et limites
- **Limité aux déploiements initiaux** : MDT est excellent pour déployer des images initiales, mais il ne gère pas les mises à jour continues ni les correctifs de sécurité.
- **Nécessite WSUS pour la gestion des mises à jour** : Si des mises à jour continues sont nécessaires, MDT devra être complété par WSUS.
- **Configuration initiale** : MDT nécessite une configuration initiale complexe pour établir des images adaptées et automatiser les déploiements efficacement.

### 2. Symantec Ghost Solution Suite

**Symantec Ghost Solution Suite** est une solution de déploiement et de gestion de postes, particulièrement utile pour le clonage de systèmes, la gestion d’images, et le déploiement d'applications sur plusieurs postes.

#### Fonctionnalités principales
- **Clonage et déploiement d'images** : Symantec Ghost permet de créer des images systèmes, facilitant le déploiement rapide de postes avec une configuration standardisée.
- **Gestion à distance** : Possibilité de gérer les installations et les mises à jour à distance.
- **Compatibilité multiplateforme** : Prend en charge différents systèmes d’exploitation, y compris Windows et Linux.

#### Avantages
- **Déploiement rapide de postes standardisés** : Ghost permet de configurer des images systèmes personnalisées et de les déployer en masse, gagnant ainsi en efficacité.
- **Solution multiplateforme** : Compatible avec Windows et Linux, utile pour gérer les machines non Windows de l'entreprise.
- **Simplicité d’utilisation** : L’interface intuitive facilite la gestion des déploiements et du suivi des installations.

#### Inconvénients et limites
- **Coût** : Symantec Ghost est une solution payante, ce qui pourrait représenter un investissement non négligeable pour l'entreprise.
- **Limité en termes de mises à jour** : Contrairement à MDT en combinaison avec WSUS, il ne gère pas directement les mises à jour de sécurité ou les correctifs de Microsoft.

### 3. Ivanti Endpoint Manager (anciennement LANDesk Management Suite)

**Ivanti Endpoint Manager** est un outil complet de gestion de parc informatique, incluant le déploiement d’images, la gestion des applications, et les mises à jour de sécurité pour Windows et autres plateformes.

#### Fonctionnalités principales
- **Gestion centralisée des mises à jour et des correctifs** : Ivanti permet de déployer des mises à jour de sécurité et des correctifs sur les systèmes d'exploitation Windows et d'autres logiciels.
- **Déploiement d’images et de logiciels** : Possibilité de créer des images de poste et de déployer des applications spécifiques selon les besoins des utilisateurs.
- **Automatisation des tâches** : Planification et automatisation des installations, mises à jour, et configurations de sécurité.

#### Avantages
- **Solution tout-en-un** : Combine le déploiement d’images et la gestion des mises à jour, éliminant le besoin de plusieurs outils.
- **Multiplateforme** : Gère les postes sous Windows et Linux, et prend en charge un large éventail de logiciels tiers.
- **Personnalisation et automatisation** : L’outil est hautement personnalisable et permet une gestion fine des déploiements, réduisant la charge de travail pour l’équipe IT.

#### Inconvénients et limites
- **Coût élevé** : Ivanti est une solution premium, ce qui implique un coût significatif, plus élevé que les autres options.
- **Complexité de mise en place** : L'installation et la configuration initiales d'Ivanti peuvent être complexes et nécessitent des compétences avancées en gestion de parc informatique.

## Comparaison et Choix de la Solution

| Solution | Fonctionnalités principales | Avantages | Inconvénients |
|----------|-----------------------------|-----------|---------------|
| **MDT** | Déploiement d'images, automatisation | Gratuit, intégré AD, personnalisable | Nécessite WSUS pour les mises à jour continues |
| **Symantec Ghost** | Déploiement d'images, clonage de système | Rapide, multiplateforme | Payant, pas de gestion des mises à jour Microsoft |
| **Ivanti Endpoint Manager** | Gestion de parc tout-en-un | Complet, multiplateforme | Coût élevé, complexe à configurer |

### Solution retenue : **MDT en combinaison avec WSUS**

La meilleure solution pour notre entreprise est de mettre en œuvre **Microsoft Deployment Toolkit (MDT)** pour le déploiement d'images, en envisageant une combinaison avec **Windows Server Update Services (WSUS)** pour la gestion des mises à jour si nécessaire. Voici les raisons de ce choix :

- **MDT** permet de créer des images systèmes adaptées aux besoins de chaque département et de simplifier les déploiements initiaux de façon efficace.
- **WSUS**, bien que non essentiel pour le déploiement d'images, peut être utilisé pour automatiser les mises à jour continues et sécuriser les postes, complétant ainsi MDT pour la gestion complète des systèmes.
- **Compatibilité avec notre architecture actuelle** : La combinaison MDT et WSUS est nativement intégrée à l’environnement Windows, minimisant les coûts et facilitant l’implémentation.

### Conclusion et Recommandations

La combinaison de **MDT** pour les déploiements initiaux et de **WSUS** pour la gestion des mises à jour répond aux exigences de l’entreprise. Elle permet une automatisation efficace des tâches IT, réduisant ainsi les interventions manuelles et optimisant le temps de travail de l’équipe.

**Limitations à prendre en compte** :
- MDT ne prend pas en charge les machines Linux, ce qui nécessitera des interventions manuelles sur les quelques postes de développement sous Linux.
- La mise en œuvre initiale de MDT demande un effort de configuration pour s’assurer de la bonne distribution des images systèmes.

Cette solution reste la plus adaptée en termes de **coût**, **compatibilité** et **simplicité d’utilisation** pour notre entreprise, et elle répond efficacement aux besoins actuels et futurs en gestion de parc informatique.
