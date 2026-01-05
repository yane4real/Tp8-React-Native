# TP 8 – React Native  
## Firebase, Authentification, Firestore & Fonctionnalités Natives (Expo)

---

## 🎯 Objectifs du TP
Ce TP a pour objectifs de :
- Configurer un projet Firebase
- Implémenter l’authentification (Email / Mot de passe & Google)
- Gérer l’état utilisateur avec Context API
- Utiliser Firestore pour stocker des données
- Synchroniser Firestore et SQLite
- Mettre en place la navigation (Stack & Drawer)
- Accéder aux fonctionnalités natives avec Expo
  - Caméra
  - Géolocalisation
  - Contacts
  - Notifications locales
- Gérer un thème clair / sombre persistant

---

## 🛠️ Technologies utilisées
- React Native (Expo)
- Firebase Authentication
- Firestore Database
- Zustand (store)
- SQLite
- AsyncStorage
- React Navigation
- Expo APIs (Camera, Location, Contacts, Notifications)

---

## 🔥 Création du projet Firebase

### Étape 1 – Créer le projet
- Accéder à : https://console.firebase.google.com
- Créer un nouveau projet
- Désactiver Google Analytics

### Étape 2 – Authentification
Activer :
- Email / Mot de passe
- Google

### Étape 3 – Firestore
- Activer Firestore Database
- Mode **test**
- Collections :
users/{uid}/todos
todos

## 📦 Installation des dépendances
```bash
npx expo install firebase
npx expo install expo-auth-session expo-web-browser
npx expo install expo-camera expo-location expo-contacts
npx expo install expo-notifications
🔐 Configuration Firebase
📄 .env
env
Copier le code
EXPO_PUBLIC_FIREBASE_API_KEY=xxxx
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=xxxx.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=xxxx
EXPO_PUBLIC_FIREBASE_APP_ID=xxxx
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=xxxxx.apps.googleusercontent.com
⚠️ Le fichier .env ne doit pas être pushé sur GitHub.

📁 Structure du projet
bash
Copier le code
/context
  ├── AuthContext.js
  └── ThemeContext.js

/services
  ├── firebase.js
  ├── firestore.js
  └── database.js

/screens
  ├── LoginScreen.js
  ├── HomeScreen.js
  ├── ProfileScreen.js
  ├── TodoListScreen.js
  ├── NativeFeaturesScreen.js
  ├── CameraScreen.js
  ├── LocationScreen.js
  ├── ContactsScreen.js
  └── NotificationsScreen.js

/navigation
  ├── AppStack.js
  ├── AppDrawer.js
  └── NativeStack.js

/store
  └── useTodoStore.js

App.js
🔑 Authentification
Méthodes supportées
Email / Mot de passe

Google Sign-In (WEB uniquement)

📌 Google Auth fonctionne uniquement avec :

bash
Copier le code
npx expo start --web
👤 Gestion de l’utilisateur
AuthContext

Détection automatique de la session

Déconnexion

Accès conditionnel aux écrans

🗃️ Firestore – Gestion des tâches
Fonctionnalités :

Ajouter une tâche

Charger les tâches par utilisateur

Supprimer une tâche

Stockage par utilisateur (users/{uid}/todos)

🔄 Synchronisation Firestore + SQLite
Firestore = source distante

SQLite = cache local

Zustand = gestion d’état globale

Synchronisation automatique au chargement

🧭 Navigation
Stack Navigator (Auth / App)

Drawer Navigator :

Mes tâches

Profil

Fonctionnalités natives

Native Stack pour les APIs Expo

🌗 Thème clair / sombre
Géré par ThemeContext

Sauvegardé avec AsyncStorage

Chargé automatiquement au démarrage

Évite le flash blanc/noir

📱 Fonctionnalités natives (Expo)
📷 Caméra
Permission caméra

Gestion refus / paramètres

Affichage en temps réel

📍 Géolocalisation
Permission foreground

Récupération latitude / longitude

👥 Contacts
Permission contacts

Lecture des noms

Affichage en liste

🔔 Notifications
Demande de permission

Notification locale immédiate

Handler obligatoire (Android)

🧪 Tests recommandés
Tester login / register

Tester Google Sign-In (WEB)

Ajouter / afficher tâches Firestore

Tester sans connexion (SQLite)

Tester chaque fonctionnalité native

Changer le thème et relancer l’app

✅ Résultat attendu
Application sécurisée avec Firebase

Données synchronisées online / offline

Navigation fluide

Thème persistant

Accès fonctionnel aux APIs natives

👨‍🎓 Réalisé par Haddouali Yassine
Étudiant EMSI – Cycle Ingénieur
Module : React Native
TP 8
