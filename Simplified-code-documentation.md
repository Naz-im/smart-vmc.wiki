# Documentation Technique - Smart VMC

## 1. Vue d'ensemble de l'architecture

Le projet **Smart VMC** est un système IoT distribué conçu pour automatiser la ventilation domestique. Il repose sur une architecture client-serveur locale hybride utilisant deux protocoles de communication :

1.  **Bluetooth Low Energy (BLE)** : Utilisé exclusivement pour la phase de **provisioning** (configuration initiale des identifiants WiFi et de la localisation).
2.  **WiFi (HTTP REST)** : Utilisé pour le fonctionnement nominal (pilotage du moteur, remontée de télémétrie, mise à jour des seuils).

---

## 2. Firmware (ESP32)

Le firmware est développé en C++ avec le framework Arduino sous PlatformIO. Il transforme l'ESP32 en un point de contrôle autonome.

### 2.1 Structure du Code
* **Fichier Principal** : `firmware/src/main.cpp`
* **Dépendances Clés** (`platformio.ini`) :
    * `NimBLE-Arduino` : Gestion optimisée de la pile Bluetooth.
    * `ESP32Servo` : Contrôle PWM du servomoteur.
    * `ArduinoJson` : Traitement des requêtes/réponses API.

### 2.2 Fonctionnalités Principales
* **Serveur Web** : Écoute sur le port **3001**.
* **Gestionnaire de Tâches (`loop`)** :
    * Vérification météo toutes les 60 secondes via l'API Open-Meteo.
    * Comparaison des données (Température, AQI) avec les seuils configurés (`tempMax`, `tempMin`, `aqiMax`).
    * Pilotage du servomoteur (Pin 13) en fonction de la logique automatique ou manuelle.
* **Persistance** : Utilisation de la librairie `Preferences` pour stocker le SSID, le mot de passe et les coordonnées GPS en mémoire non-volatile (Flash), permettant une reconnexion automatique après coupure de courant.

### 2.3 Service BLE (GATT)
Le service Bluetooth est actif au démarrage pour permettre la configuration.
* **Service UUID** : `4fafc201-1fb5-459e-8fcc-c5c9c331914b`
* **Caractéristiques** :
    * `CHAR_CONFIG` (Write) : Reçoit la configuration au format `SSID;PASSWORD;LAT;LON`.
    * `CHAR_IP` (Read) : Expose l'adresse IP locale une fois la connexion WiFi établie.

---

## 3. Application Mobile (Android)

L'application est développée en **React Native** (TypeScript) et sert d'interface homme-machine.

### 3.1 Architecture Logicielle
* **Point d'entrée** : `App.tsx` gère la navigation conditionnelle entre l'écran de configuration (`SETUP`) et le tableau de bord (`DASHBOARD`).
* **Hooks Personnalisés** :
    * `useBLE.ts` : Encapsule la logique de scan, connexion et écriture BLE. Gère les permissions Android (`ACCESS_FINE_LOCATION`, `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`).
    * `useWindowApi.ts` : Interface client HTTP. Centralise les appels `fetch` vers l'ESP32 pour récupérer le statut ou envoyer des commandes.

### 3.2 Flux de Données
1.  **Découverte** : L'app scanne les périphériques BLE nommés `ESP32_SmartWindow`.
2.  **Configuration** : Envoi des credentials WiFi via BLE.
3.  **Handover** : L'app lit l'IP attribuée à l'ESP32 via BLE, puis bascule en mode HTTP pour toutes les interactions futures.

---

## 4. Référence de l'API (Interne)

L'ESP32 expose une API RESTful JSON sur le port `3001`.

### `GET /api/window/status`
Récupère l'état complet du système.

**Réponse (200 OK) :**
```json
{
  "isOpen": true,        // État physique du clapet (true = ouvert)
  "temp": 21.5,          // Température extérieure (API Météo)
  "aqi": 10,             // Indice Qualité Air
  "targetAngle": 90,     // Angle du servomoteur (0-90)
  "autoMode": true,      // Mode automatique actif
  "tMax": 30.0,          // Seuil Temp. Max
  "tMin": 18.0,          // Seuil Temp. Min
  "aqiMax": 50           // Seuil Pollution Max
}
```
```
POST /api/window/control
```
Envoie une commande d'action ou de configuration.

### Paramètres (JSON Body) :

    Pilotage Manuel :
```
        {"action": "open"} (Ouvre à 100%)

        {"action": "close"} (Ferme à 0%)

        {"angle": 45} (Ouvre à un angle précis)
```
        Note : Ces commandes désactivent automatiquement le mode auto.

    Changement de Mode :
```
        {"autoMode": true} (Réactive l'automatisme météo)
```
    Configuration des Seuils :
```
        {"tMax": 28, "tMin": 19, "aqiMax": 40} (Met à jour les règles d'ouverture)
```
## 5. Guide d'Installation et de Build
Prérequis

    * **Hardware** : ESP32 DevKit V1, Servomoteur SG90/MG996R.

    * **Software** : VS Code (PlatformIO), Node.js, Android Studio (SDK).

### 5.1 Flasher le Firmware

    * Ouvrir le dossier firmware dans VS Code.

    * Connecter l'ESP32 en USB.

    * Lancer la tâche PlatformIO: Upload.

    * Surveiller le moniteur série (115200 bauds) pour voir les logs de démarrage.

### 5.2 Installer l'Application Mobile

    Accéder au dossier mobile :
```Bash
cd mobile
npm install
```

Lancer le serveur de développement :
```Bash
npm start
```
Dans un second terminal, déployer sur le device connecté :
```Bash
npm run android
```