# MAITOVIEW - Android ViewModel & LiveData Demo

### Auteur : AIT OURAJLI MOHAMED

![Android Version](https://img.shields.io/badge/Android-15%2B-green.svg)
![Java](https://img.shields.io/badge/Language-Java-orange.svg)
![Jetpack](https://img.shields.io/badge/Jetpack-2.10.0-blue.svg)

---

## 📌 À propos du projet
**MAITOVIEW** est une application de démonstration conçue pour illustrer la gestion du cycle de vie Android à l'aide des composants **Jetpack**. L'objectif principal est de montrer comment les données peuvent survivre à des changements de configuration (comme la rotation de l'écran) sans perte d'état.

---

## 🚀 Fonctionnalités
- **Compteur réactif** : Incrémentation, décrémentation et réinitialisation de la valeur.
- **Persistance des données** : Utilisation du `ViewModel` pour conserver le score lors des rotations.
- **UI Lifecycle-Aware** : Mise à jour automatique de l'interface via `LiveData`.
- **Interface Adaptive** : Support du mode Portrait et Paysage (via `ScrollView`).

---

## 📸 Aperçu (Screenshots)

| Mode Portrait | Mode Paysage |
| :---: | :---: |
| <img width="421" height="877" alt="Screenshot 2026-05-13 164635" src="https://github.com/user-attachments/assets/181d8e43-8eef-462f-bc3f-d667791a1c0e" /> | <img width="1919" height="986" alt="Screenshot 2026-05-13 164704" src="https://github.com/user-attachments/assets/9197e4da-5eaf-4581-ac3d-125ae005cb0b" /> |
| *La donnée (3) est affichée.* | *La donnée (3) survit à la rotation.* |

---

## 🛠️ Stack Technique
- **Language** : Java
- **Architecture** : MVVM (Model-View-ViewModel)
- **Composants Jetpack** :
  - `ViewModel` : Gère la logique métier et survit aux destructions d'Activity.
  - `LiveData` : Notifie l'UI des changements de données de manière sécurisée.
  - `ViewModelProvider` : Gère l'instanciation des ViewModels.
- **UI** : XML avec `ScrollView` pour assurer la compatibilité multi-orientation.

---

## ⚙️ Installation & Configuration
Le projet utilise le système **Version Catalog** (`libs.versions.toml`) pour la gestion des dépendances :

```toml
[versions]
lifecycle_version = "2.10.0"

[libraries]
lifecycle-viewmodel = { group = "androidx.lifecycle", name = "lifecycle-viewmodel", version.ref = "lifecycle_version" }
lifecycle-livedata = { group = "androidx.lifecycle", name = "lifecycle-livedata", version.ref = "lifecycle_version" }
```

---

## 🧠 Concepts Appris
1. Destruction/Recréation : Comprendre pourquoi une variable int count classique revient à zéro lors d'une rotation.
2. ViewModelStore : Comment Android stocke le ViewModel en dehors du cycle de vie de l'Activity.
3. Observateurs : Utilisation de observe(this, ...) pour éviter les fuites de mémoire (Memory Leaks).

---

Projet réalisé dans le cadre de l'apprentissage de l'architecture Android moderne (2026).
