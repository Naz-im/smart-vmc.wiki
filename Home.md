# Projet Smart VMC - Ventilation domestique intelligente

## Description du projet

Le projet Smart VMC est une solution de gestion automatisée de la ventilation domestique. En s'appuyant sur des données environnementales en temps réel (via API) et une connectivité hybride (BLE/WiFi), le système ajuste mécaniquement l'ouverture d'un clapet pour optimiser le renouvellement de l'air sans intervention humaine, avec une application mobile dédiée.

Ce projet a été réalisé dans le cadre du cours Projets Objets Connectés et met en œuvre des compétences en :
* Systèmes embarqués
* IoT
* Développement mobile
* Intégration matériel / logiciel.

## Équipe projet

Notre équipe projet est composé : 
* Vincent Canaguy - Développement Mobile (React Native) & UI/UX Design
* Tayeb Nazim Djeradi - Lead Firmware & Architecture IoT
* Aladji Kassoum BINI - Documentation & intégration
* Yahya Er-Rahmaouy - Documentation & Découpage Laser

## Problématique

Aujourd'hui, l'utilisateur fait face à un compromis permanent :
* Santé : L'air intérieur est souvent 5 fois plus pollué que l'air extérieur (CO2, COV, humidité).
* Énergie : Ouvrir les fenêtres en hiver entraîne une perte énergique massive.
* Pollution extérieure : Ouvrir lors d'un pic de pollution est contre-productif.

Les systèmes de ventilation classiques ne tiennent que rarement compte :
* de la qualité de l’air extérieur,
* des conditions météo,
* ni des préférences utilisateur.

**Pourquoi Smart VMC change la donne ?**

Smart VMC propose une ventilation intelligente et contextuelle capable de :
* prendre des décisions autonomes à partir de données objectives,
* s’adapter aux conditions environnementales en temps réel,
* offrir un contrôle manuel simple et rapide via une application mobile.

Même sous forme de prototype, le projet répond partiellement mais concrètement à la problématique en démontrant :
* la faisabilité technique
* l’intérêt fonctionnel
* et le potentiel d’évolution vers un produit réel.

## Architecture

Notre système repose sur l'architecture suivante (la documentation simplifiée est disponible [ici](https://github.com/Naz-im/smart-vmc/wiki/Simplified-code-documentation) et [manuel utilisateur](https://github.com/Naz-im/smart-vmc/blob/master/docs/manuelUtilisateur.md)):

ESP32 : intelligence embarquée et pilotage matériel

Application mobile : interface utilisateur React Native/TypeScript. Communication avec l'ESP32 via des requêtes REST (JSON) et configuration initiale via BLE.

Firmware : Développé sous PlatformIO (C++). Utilisation de Preferences.h pour la persistence des données

La communication se fait de la façon suivante : 
| Technologie | Usage |
|------------|------|
| **BLE (Bluetooth Low Energy)** | Provisioning initial (WiFi, localisation) |
| **WiFi / HTTP** | Fonctionnement nominal, contrôle et monitoring |
| **API Open-Meteo** | Température, qualité de l’air (AQI) |

La documentation précise du code généré grâce à Doxygen est disponible dans le folder `docs` du projet. [Documentation de code détaillée](https://github.com/Naz-im/smart-vmc/blob/master/docs/Doxyfile.pdf)

## Matériel utilisé

Pour réaliser ce projet, nous avons utilisé l'ensemble des composants suivant.

| Composant | Référence | Rôle |
|---------|----------|------|
| Microcontrôleur | ESP32 DevKit V1 | Cerveau du système |
| Actionneur | Servomoteur (SG90 / MG996R) | Ouverture mécanique du clapet |
| Alimentation | USB 5V | Alimentation prototype |
| Divers | Câbles, Breadboard, supports | Intégration |

## Scénario d'Utilisation

**1. Provisioning (Mise en service)**

C'est l'étape la plus critique techniquement. Pour éviter de "hardcoder" les identifiants WiFi :
* L’utilisateur lance l’application.
* Il accède à l’onglet WiFi Setup.
* Il entre ses identifiants WiFi et sa localisation.
* L’application détecte ESP32_SmartVMC via BLE.
* Les données sont transmises.
* L’ESP32 redémarre connecté.

L'objectif ici est de simplifier au maximum l’onboarding sans câble.

L'image ci-dessous montre l'écran de configuration BLE

<p align="center">
    <img src="https://github.com/Naz-im/smart-vmc/blob/master/docs/assets/FirstConnection.png" alt="First Connection" width="300"/>
</p>

**2. Mode Automatique**

Le système fonctionne sans intervention utilisateur.
* Ouverture : S'il fait bon (ex: 22°C) et que l'air est sain (AQI < 50), le clapet s'ouvre. 
* Fermeture de sécurité : Si un pic de pollution est détecté ou si la température est extrême, le clapet se ferme automatiquement. 

**3. Contrôle Manuel & Réglages**

C'est la phase où l'utilisateur souhaite reprendre la main.
Il désactive le "Mode Automatique" dans l'application. Il utilise le slider (0–100°) pour régler l'ouverture précise (ex: 41°). L'ordre est envoyé instantanément à l'ESP32 pour être exécuté. Il peut aussi ajuster les seuils de température et de pollution dans l'onglet **Réglages**.

L'écran de contrôle manuel est représenté par la figure c-dessous.

<p align="center">
    <img src="https://github.com/Naz-im/smart-vmc/blob/master/docs/assets/ManualControl.png" alt="Manual contrôl" width="300"/>
</p>

Et voici un aperçu de l'onglet **Réglages**.

<p align="center">
    <img src="https://github.com/Naz-im/smart-vmc/blob/master/docs/assets/Settings.png" alt="Settings" width="300"/>
</p>

### Vidéo de démonstration

La vidéo est disponible dans le répertoire `docs` ou visible ici:

https://github.com/user-attachments/assets/53068922-e92f-4113-b0c2-a5b1ff5849e0

### Documentation technique

Vous pouvez accéder à la documentation technique complète de Smart VMC [ici](https://github.com/Naz-im/smart-vmc/wiki/Simplified-code-documentation).

## Tests

Pour valider le bon fonctionnement du projet Smart VMC, nous avons mis en place des tests à plusieurs niveaux couvrant la logique embarquée, l’application mobile et l’intégration du système.

* **Tests unitaires firmware** : Validation de la logique de décision automatique (ouverture/fermeture selon température et qualité de l’air). Les principaux scénarios nominaux et de protection ont été testés avec succès.

* **Tests unitaires application mobile** : Vérification du bon affichage des états du système, des alertes de sécurité et du comportement de l’interface utilisateur dans les différents modes (manuel/automatique).

* **Tests d’intégration** : Tests de communication réelle via WiFi permettant de vérifier l’exécution correcte des commandes (ouverture, fermeture, changement de mode) et la synchronisation des états entre l’ESP32 et l’application.

Une documentation complète des tests est disponible [ici](https://github.com/Naz-im/smart-vmc/blob/master/docs/descriptionTests.md).

## Difficultés rencontrées

Nous avons rencontrés plusieurs difficultés tout au long de ce projet

* **Première sujet complexe**

* Projet de genouillère connectée avec une chercheuse start-up
* Manque de définition claire initiale du projet ==> perte de 2 mois.
* Ajustement constant des objectifs.
* Communication difficile entre la chercheuse et nous.

* **Impression 3D**

La principale difficulté que nous avons rencontrée concerne l'impression 3D. La modélisation 3D a représenté un **véritable défi pour notre équipe**, car nous n’avions pas d’expérience préalable dans ce domaine. Cette phase nous a donc demandé **beaucoup de temps**, aussi bien pour ajuster les dimensions et assurer l’assemblage correct des pièces. Effectivement, nous avons découvert que cette impression n'était pas "magique" mais qu'il fallait prendre en compte que la machine avait besoin d'une base afin de monter ses pièces.
Malgré ces difficultés, cette étape a été essentielle pour valider le fonctionnement mécanique du prototype et démontrer la faisabilité concrète de notre solution.

* **Changement d'infrastructure**

Durant notre développement, nous avons choisi de changer d'infrastructure en passant d'un backend sur serveur à un backend directement sur l'ESP. Cette décision fût prise dans la volonté d'un système simple en mode "plug and play" qu'un serveur devant tourner sur machine ne permettait pas. Cela nous a demandé une refactorisation complète ainsi qu'une mise en place d'un serveur sur l'ESP.

## Budget & charge de travail

### Coût matériel

L'estimation de notre budget pour ce beau projet est détaillé dans le tableau ci-dessous.
| Élément | Coût estimé |
|------|------------|
| ESP32 | 8 € |
| Servomoteur | 6 € |
| Câbles & divers | 3 € |
| **Total** | **17€** |

Quant à la charge de travail, Smart VMC nous a été chronophage. Le tableau suivant en est l'illustration parfaite.
Sur les **120 heures** passées sur ce projet, la répartition est la suivante.
| Poste | Part du temps |
|------|---------------|
| Firmware embarqué | 60 % |
| Application mobile | 30 % |
| Intégration & prototypage | 10 % |

## Bilan du projet

### Objectifs atteints

* Ventilation pilotable à distance

Le système permet de contrôler l’ouverture du clapet de ventilation à distance via une application mobile dédiée. Les commandes envoyées par l’utilisateur sont transmises à l’ESP32 et exécutées de manière fiable et quasi instantanée, offrant une véritable interaction temps réel avec le dispositif.

* Mode automatique autonome
Un mode automatique a été implémenté directement dans le firmware embarqué. Celui-ci permet au système de prendre des décisions sans intervention humaine, en fonction des données météo et de qualité de l’air récupérées via une API externe. Cette autonomie rend le système résilient, même lorsque l’application mobile n’est pas active.

* Application mobile fonctionnelle

L’application mobile développée en React Native constitue une interface complète de monitoring et de contrôle. Elle permet à l’utilisateur de visualiser l’état du système, de basculer entre les modes automatique et manuel, de régler les seuils de décision et d’envoyer des commandes personnalisées à l’actionneur.

* Architecture IoT complète et cohérente

Le projet repose sur une architecture IoT structurée et réaliste, intégrant communication BLE pour la configuration initiale, WiFi/HTTP pour l’exploitation courante et services tiers pour l’enrichissement des données. Cette architecture reflète des choix techniques proches de ceux utilisés dans des produits connectés réels.

### Limites actuelles

* Dépendance à Internet: Le fonctionnement automatique du système repose actuellement sur des APIs météo et de qualité de l’air externes. En l’absence de connexion Internet, le dispositif perd une partie de son intelligence décisionnelle.

* Absence de capteurs physiques : Dans ce prototype, aucune mesure locale (température, humidité, CO₂) n’est effectuée. Les décisions sont basées uniquement sur des données extérieures, ce qui limite la précision du contrôle de la qualité de l’air intérieur.

* Régulation simplifiée: La logique de décision repose sur des seuils fixes (tout ou rien ou paliers simples). Bien que fonctionnelle, cette approche ne permet pas encore une régulation fine et progressive des flux d’air.

* Sécurité: Actuellement tout le monde possédant l'application peut se connecter à l'ESP et modifier le comportement de la VMC *

## Future Works

Le projet Smart VMC constitue une base fonctionnelle solide, mais de nombreuses pistes d’amélioration ont été identifiées au cours de son développement. Ces évolutions permettraient d’augmenter la précision, la robustesse et le potentiel d’industrialisation du système.

### Améliorations techniques

**1. Mode hors-ligne (autonomie locale)**

Une évolution majeure consisterait à intégrer des capteurs physiques directement au système, tels que le BME280 (température, humidité) et le MQ-135 (qualité de l’air/CO₂).
Cela permettrait au dispositif de fonctionner de manière totalement autonome, sans dépendre d’une connexion Internet ni de services tiers, tout en améliorant la pertinence des décisions liées à la qualité de l’air intérieur.

**2. Intégration domotique**

L’ajout du support du protocole MQTT ouvrirait la voie à une intégration native avec des plateformes domotiques existantes telles que Home Assistant. Le système pourrait alors s’inscrire dans un écosystème plus large (chauffage, capteurs, volets, etc.) et participer à des scénarios domotiques avancés.

**3. Régulation avancée du débit d’air**

Actuellement basée sur des seuils fixes, la logique de contrôle automatique pourrait évoluer vers une régulation plus souple. Cette approche permettrait une ouverture progressive et plus fine du clapet de ventilation, ce qui améliorait le confort thermique et réduisant les cycles d’ouverture/fermeture brusques.

**4. Utilisation de VMC réelles (passage du prototype au matériel industriel)**

Dans la version actuelle du projet, le système de ventilation est représenté par une VMC imprimée en 3D, utilisée comme support de démonstration et de validation fonctionnelle (commande moteur, logique automatique, interaction avec l’application mobile).
Dans une perspective d’évolution du projet, il serait idéal et préférable d’utiliser des VMC réelles du commerce, conçues pour un usage domestique conforme aux normes de sécurité, de débit d’air et de durabilité.


**5. Finaliser la partie sécurité avancée**

Dans la version actuelle du projet, nous avons passé le mode avancé de sécurité (avec potentiomètre branché sur le moteur et PIN 34), il faudra donc rajouter ce dernier physiquement pour assurer le bon fonctionnement du système de sécurité. Le code a été adapté pour prendre en charge ce dernier.

### Vision à long terme

**1. Déploiement multi-pièces**

Le système pourrait être étendu à plusieurs pièces d’un logement, avec une coordination entre différents modules Smart VMC afin d’optimiser globalement la qualité de l’air et les flux de ventilation.

**2. Historique cloud et analyse des données**

La mise en place d’un stockage cloud des données (ouvertures, mesures, événements) permettrait de proposer des fonctionnalités avancées telles que l’historique, des graphiques, des statistiques d’usage ou encore des recommandations automatiques basées sur les habitudes de l’utilisateur.

**3. Potentiel de commercialisation**

Grâce à l’utilisation de composants peu coûteux et à une architecture logicielle flexible, le projet présente un réel potentiel de commercialisation pour des logements connectés à faible coût. Avec l’ajout de capteurs et de fonctionnalités avancées, Smart VMC pourrait évoluer vers une solution viable pour le marché grand public ou semi-professionnel.

