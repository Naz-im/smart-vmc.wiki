# Accueil - Projet Smart VMC

Bienvenue sur le Wiki officiel du projet **Smart VMC**. Ce projet IoT vise à rendre la ventilation domestique intelligente, autonome et pilotable à distance via une application mobile.

---

## 1. L'Équipe
Ce projet a été réalisé par :
* **Aladji Kassoum BINI**
* **Tayeb Nazim Djeradi**
* **Vincent Canaguy**
* **Yahya Er-Rahmaouy**

---

## 2. Problématique & Solution

### Le constat
Dans l'habitat moderne, la gestion de l'air est un dilemme constant :
1.  **Ouvrir les fenêtres** est nécessaire pour évacuer l'humidité et le CO₂, mais cela peut refroidir le logement ou faire entrer de la pollution (particules fines, pollen).
2.  **Laisser fermé** préserve la chaleur mais favorise les moisissures et l'air vicié.

### Notre solution : Smart VMC
Nous avons conçu un dispositif capable de **prendre des décisions autonomes** basées sur des données objectives. Le système :
* Analyse la météo locale et la qualité de l'air (via API Open-Meteo).
* Pilote un actionneur (servomoteur) pour ouvrir ou fermer l'aération.
* Offre une interface mobile complète pour le monitoring et le contrôle manuel.

---

## 3. Architecture & Matériel

### Architecture Technique
Le système repose sur une communication hybride **BLE (Bluetooth Low Energy)** pour la configuration initiale et **WiFi/HTTP** pour le fonctionnement courant.

| Composant | Technologie | Rôle |
| :--- | :--- | :--- |
| **Microcontrôleur** | ESP32 (C++ / PlatformIO) | Cerveau du système. Gère le WiFi, le BLE et le servomoteur. |
| **App Mobile** | React Native + TypeScript | Interface utilisateur (Android). Gère le provisioning BLE et le contrôle HTTP. |
| **Actionneur** | Servomoteur (type SG90 ou MG996R) | Simule l'ouverture mécanique du clapet de ventilation (0° à 90°). |
| **Données** | Open-Meteo API | Fournit la température extérieure et l'indice de qualité de l'air (AQI). |

### Fonctionnement du Firmware
1.  **Démarrage :** Lancement du service BLE pour attendre la configuration WiFi si non connectée.
2.  **Connexion :** Une fois le SSID/MDP reçus, l'ESP32 se connecte au WiFi et lance un serveur Web embarqué.
3.  **Boucle de contrôle :**
    * Récupération des données météo toutes les 60s.
    * Comparaison avec les seuils utilisateur (`tempMax`, `tempMin`, `aqiMax`).
    * Pilotage du servomoteur en conséquence.

---

## 4. Scénario d'utilisation

### Étape 1 : Installation et Onboarding (Provisioning)
À la première utilisation, l'ESP32 n'est pas connecté.
1.  L'utilisateur lance l'application mobile.
2.  Dans l'onglet **"Wifi Setup"**, il entre ses identifiants WiFi et sa géolocalisation.
3.  L'application scanne et détecte l'appareil `ESP32_SmartWindow` via Bluetooth.
4.  Les identifiants sont envoyés à l'ESP32 qui les sauvegarde et redémarre connecté.

TODO: Rajouter un screen de l'écran Setup de l'app mobile

### Étape 2 : Mode Automatique (Fonctionnement nominal)
Le système fonctionne seul sans intervention :
* **Ouverture :** S'il fait bon (ex: 22°C) et que l'air est sain (AQI < 50), le clapet s'ouvre.
* **Fermeture de sécurité :** Si un pic de pollution est détecté ou si la température est extrême, le clapet se ferme automatiquement.

TODO: Rajouter un screen du Dashboard affichant Ouverte/Fermée

### Étape 3 : Contrôle Manuel & Réglages
L'utilisateur souhaite reprendre la main :
1.  Il désactive le "Mode Automatique" dans l'app.
2.  Il utilise le **slider** pour régler l'ouverture précise (ex: 45°).
3.  L'ordre est exécuté quasi-instantanément.
4.  Il peut aussi ajuster les seuils de température et de pollution dans l'onglet "Réglages".

TODO: Rajouter la vidéo

---

## 5. Budget & Temps

### Matériel (BOM - Bill of Materials)
Coût optimisé grâce à l'utilisation d'API Open Data plutôt que de capteurs physiques coûteux pour ce prototype.

| Élément | Prix Unitaire (Est.) |
| :--- | :--- |
| ESP32 DevKit V1 | 8.00 € |
| Servomoteur | 6.00 € |
| Câblage & Divers | 3.00 € |
| **Total Matériel** | **~17.00 €** |

### Temps de développement
* **Volume horaire total :** ~120 heures cumulées.
* **Répartition :** 60% Firmware, 30% Application Mobile, 10% Intégration et impression 3D/Laser.

---

## 6. Bilan

### Objectifs atteints
**Connectivité totale :** Passage fluide du BLE au WiFi.
**Autonomie :** Logique de décision embarquée sur l'ESP32 (résilient aux pannes de téléphone).
**Interface Moderne :** Application React Native fluide et intuitive.

### Défis techniques
Le principal défi a été la gestion de la pile Bluetooth sur Android (permissions, scan) et la synchronisation bidirectionnelle de l'état (l'app doit savoir si le moteur a bougé tout seul cause météo).

---

## 7. Future Works (Améliorations)

1.  **Mode Offline :** Intégration de capteurs physiques (BME280, MQ-135) pour ne plus dépendre d'Internet.
2.  **Domotique :** Support MQTT pour Home Assistant.
3.  **Régulation PID :** Ouverture progressive plutôt que tout-ou-rien pour une régulation fine de la température.
4.  **Sécurité :** Détection de blocage moteur par mesure de courant.

---

## Annexe : Installation Rapide

### Firmware
1. Ouvrir le dossier `firmware` dans **VS Code** (avec extension PlatformIO).
2. Connecter l'ESP32 en USB.
3. Cliquer sur la flèche "Upload" dans la barre inférieure.

### Application Mobile
```bash
cd mobile
npm install
npm start
# Dans un autre terminal :
npm run android