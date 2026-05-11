 <p align="center">
  <img  alt="image" src="./Asset-Doc/Logo/Oriento.png" />
</p>

Oriento est une application interactive pour la course d’orientation permettant aux organisateurs de créer des parcours, de suivre la progression des participants en temps réel et de détecter les tricheries, tandis que les joueurs disposent d'outils mobiles de navigation et de validation.

## 📋 Sommaire

- [🚀 Stack Technique](#stack-technique)
- [✨ Fonctionnalités](#fonctionnalités)
- [📖 Visuel d'Oriento](#visuel-doriento)
  - [Interface de Création](#interface-de-creation-de-parcours)
  - [Interface de Monitoring](#interface-de-monitoring)
  - [Interface Mobile](#interface-application-mobile)
- [⚙️ Documentation Technique](#documentation-technique)
- [📄 Licence](#licence)

---

## 🚀 Stack Technique
<a name="stack-technique"></a>

| 💻 Web (Organisateur) | Version | | | 📱 Mobile (Joueur) | Version |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **React** | `18.3.1` | | | **Ionic** | `8.0.0` |
| **Leaflet** | `1.9.4` | | | **Capacitor** | `6.1.2` |
| **SQLite** | `5.1.7` | | | **TypeScript** | `5.1.6` |
| **Router** | `6.27.0` | | | **Vite** | `5.2.0` |


---

## ✨ Fonctionnalités
<a name="fonctionnalités"></a>

### Application Web (Organisateur)
- 📍 **Création de parcours** : Géocodage et positionnement de 15 balises maximum sur une carte interactive.
- 💾 **Gestion de fichiers** : Sauvegarde et chargement des parcours au format **JSON** pour une réutilisation ultérieure.
- 🔄 **Continuité de Session** : Système de reconnexion automatique permettant de restaurer l'état du monitoring et du parcours en cas de rafraîchissement ou de fermeture de la page.
- 📊 **Monitoring Live** : Suivi des données par balise / joueurs et traçage des parcours de chaque coureur en temps réel sur carte interactive.
- 🚷 **Anti-Triche** : Détection de vitesse excessive, de balises hors-zone ou non identifiées.
- 🔐 **Sécurité & Confidentialité** :
    - **Protocole HTTPS** : Sécurisation intégrale des échanges entre le serveur et les clients.
    - **Authentification par Clé** : Attribution d'une clé API unique par utilisateur pour sécuriser les accès.
    - **Sessions Éphémères** : Suppression automatique de toutes les données de session en base de données après 24h.
    - **Contrôle d'accès** : Gestion de compte double pour prévenir les usurpations.
- 📄 **Rapports** : Classement en direct et export PDF détaillé (vitesse, temps, trajet).

### Application Mobile (Joueur)
- 🔑 **Connexion Simplifié** : Connexion rapide via un code de session unique fourni par l'organisateur et un identifiant.
- 🔄 **Continuité de Session** : Reconnexion automatique à la session de course en cours après un redémarrage de l'application ou un problème réseau, sans perte de progression.
- 🧭 **Navigation** : Carte à zoom limité (simulation de carte physique) et boussole.
- ✅ **Validation** : Lecteur QR Code intégré pour le pointage des balises.
- 📡 **Temps Réel** : Synchronisation GPS continue et mise à jour constante de l'historique des balises pointées.
- 📶 **Résilience Réseau** : Gestion intelligente des déconnexions avec mise en mémoire tampon des positions et des validations en cas de perte de signal.
- 📋 **Bilan** : Réception des résultats et du rapport individuel en fin de course.

---

## 📖 Visuel d'Oriento
<a name="visuel-doriento"></a>

### 🛠️ Interface de Création de Parcours (Web)
<a name="interface-de-creation-de-parcours"></a>
Concevez la structure de votre course avant de la lancer.

![Capture Création](./Asset-Doc/IHM/MainPage.png)
![Capture Création](./Asset-Doc/IHM/MainPage-reload.png)

* 🗺️ **Éditeur de Carte** : Placement interactif des balises par clic sur la carte (limité à 15 marqueurs).
* 🏗️ **Actions Principales** :
    * **Créer la session** : Génère le code unique et active le monitoring.
    * **Charger un parcours** : Importe instantanément un fichier **JSON** pour restaurer un tracé existant.
* 🧭 **Outils de navigation** : Zoom, recherche de lieux et géolocalisation intégrés pour un placement précis.
* 🔄 **Reconnexion Automatique** : Demande de reconnexion automatique en cas de fermeture de la page.

### 🖥️ Interface de Monitoring (Web)
<a name="interface-de-monitoring"></a>
Pilotez la course et surveillez l'intégrité de la compétition.

![Capture Monitoring](./Asset-Doc/IHM/Monitoring.png)

![Capture Monitoring](./Asset-Doc/IHM/Monitoring-classment.png)

* **🔝 Accès** : Code de session unique pour les coureurs et export du parcours.
* **📌 Balises** : Compteur de passages cliquable pour voir l'heure précise de validation.
* **🗺️ Suivi Live** : Tracés colorés par coureur, indicateur d'anomalies (🚷) et de temps d'arrêt (📴).
* **🏅 Bilan** : Classement dynamique et génération de rapports PDF.

### 📱 Interface Application Mobile (Android)
<a name="interface-application-mobile"></a>
L'outil de terrain pour les participants.

![Capture Mobile](./Asset-Doc/IHM/Mobile-Screen.png)

* **🔝 Connexion** : Entrée identifiant + code de session avec échange de clés sécurisé.
* **🔄 Reconnexion Automatique** : Demande de reconnexion automatique à la session en cas de fermeture non voulue de l'application.
* **📌 Action** : Scanner un QR Code pour valider immédiatement une balise.
* **🗺️ Navigation** : Visualisation de la boussole.
* **🏁 Fin** : Chronomètre et téléchargement du rapport de performance personnel.

---


## ⚙️ Documentation Technique
<a name="documentation-technique"></a>

### 🏗️ Architecture Globale
```text
                                          ┌─────────────────────────────┐
                                          │      SERVEUR ORIENTO        │
                                          │ (Héberge Web + API + BDD)   │
                                          │                             │
                                          │   ┌─────────────────────┐   │
                                          │   │   Interface Web     │   │
                                          │   │  (Admin/Monitoring) │   │
                                          │   └──────────┬──────────┘   │
                                          │              │              │
                                          │   ┌──────────┴──────────┐   │
                                          │   │  Base de Données    │   │
                                          │   │      SQLite         │   │
                                          │   └──────────┬──────────┘   │
                                          │              │              │
                                          └──────────────┼──────────────┘
                                                         ▲
                                                         │
                                                [ Requêtes HTTPS ]
                                          (Auth, Sync GPS, Scans Balises)
                                                         │
                                                         ▼
                                        ┌────────────────┴────────────────┐
                                        │                                 │
                                ┌───────┴───────┐                 ┌───────┴───────┐
                                │  App Mobile 1 │       ...       │  App Mobile N │
                                └───────────────┘                 └───────────────┘
```
Communication bidirectionnelle assurant l'authentification et la synchronisation des positions GPS entre le serveur et les applications mobiles.

### 🔑 Authentification et Sécurité

* **Connexion Mobile** : Processus de ralliement via code unique et identifiant.

  ![Auth](./Asset-Doc/doc-tech/authMobile.png)
  
* **Sûreté des données** : Protection de l'intégrité des données de session et des classements.

  ![Sécurité](./Asset-Doc/doc-tech/Safeto.png)

### 🚀 Logique de Création et Fonctionnement Mobile

* **Flux de création** : Instanciation technique du parcours en base de données.

  ![Création](./Asset-Doc/doc-tech/CreationDeSession.png)
  
* **Fonctions Cœur Web** : Traitement et affichage des données.

  ![Fonctionnement Monitoring](./Asset-Doc/doc-tech/mainFunc.png)
  
* **Fonctions Cœur Mobile** : Traitement GPS et gestion de la validation QR code.

  ![Fonctions Mobile](./Asset-Doc/doc-tech/mainFuncMobile.png)
  
---

### 🗄️ Architecture de la Base de Données

 ![SchemaBDD](./Asset-Doc/doc-tech/BDD-Schema.png)

Le système repose sur une base **SQLite** structurée pour le monitoring en temps réel et la gestion éphémère (purge automatique après 24h).

#### 🏗️ Configuration du Parcours
* **`sessions`** : Stocke la configuration globale (ID unique, coordonnées du centre de la carte, expiration et image de fond en Base64).
* **`beacons`** : Définit les points de passage (coordonnées, couleur visuelle et QR Code généré en Base64).

#### 🔐 Sécurité & Accès
* **`keys`** : Gère le cycle de vie des accès.
    * `AUTH` : Tokens d'authentification éphémères (5 min).
    * `DATA` : Clés API sécurisant les échanges joueurs (24h).
* **`users`** : Répertorie les participants connectés, leur couleur d'identification et leur clé de données associée.

#### 📊 Collecte & Monitoring (Temps Réel)
* **`userCoordDatas`** : Historique des positions GPS pour le tracé des parcours.
* **`userBeaconDatas`** : Registre des balises validées par chaque joueur.
* **`userUptime`** : Surveillance de l'état de l'application (Actif/Pause).
* **`userSpeed`** : Module **anti-triche** analysant la cohérence des déplacements.

#### ⚡ Optimisation
* **`VIEW_valideDataDetailled`** : Vue SQL agrégée pour récupérer instantanément l'état global de la course sans requêtes complexes.

> **Note sur l'intégrité :** Le schéma utilise des **suppressions en cascade**. La suppression d'une session nettoie automatiquement toutes les données liées (balises, clés, joueurs).



---

## 📄 Licence
<a name="licence"></a>
Ce projet est privé. Le code source n'est pas disponible publiquement.
