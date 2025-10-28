# 💼 JobBoard

## 📝 Description du projet
**JobBoard** est une application web simple pour gérer les **offres d’emploi** et le **profil utilisateur**.  
L’utilisateur peut ajouter, modifier, supprimer et rechercher des offres, les ajouter aux favoris, et mettre à jour ses informations personnelles.  

---

## 🌟 Fonctionnalités principales
- ✅ **CRUD complet** : Ajouter, modifier, supprimer et afficher des offres  
- 🔍 **Recherche et filtres avancés** (mot-clé, compétences, type de contrat, localisation)  
- ⭐ **Système de favoris** avec sauvegarde automatique dans LocalStorage  
- 👤 **Gestion du profil utilisateur** (nom, email, compétences, préférences)  
- ⚙️ **Validation des formulaires** avec messages d’erreur en temps réel (HTML5 + JS)  
- 📱 **Interface responsive** adaptée aux mobiles et ordinateurs  

---

## 🧰 Technologies utilisées
| Technologie | Rôle |
|--------------|------|
| **HTML5** | Structure et contenu du site |
| **CSS3 (Grid / Flexbox)** | Mise en page moderne et responsive |
| **JavaScript (Vanilla)** | Logique du site et interactions |
| **LocalStorage API** | Sauvegarde locale des données |
| **JSON** | Chargement et gestion des données |

---

## 📁 Structure du projet


📁 jobboard/
│
├── index.html # Page principale
│
├── 📂 assets/
│ ├── styles.css # Feuille de style principale
│ └── starter.js
│
├── 📂 data/
│ └── data.json # Données des offres d’emploi
│
├── 📂 js/
│ ├── main.js # Point d’entrée de l’application
│ ├── formValidation.js # Validation des formulaires
│ ├── searchFilter.js # Recherche et filtres
│ ├── crudOperations.js # Ajout, modification, suppression
│ ├── favorites.js # Gestion des favoris
│ ├── profile.js # Gestion du profil utilisateur
│ 
│
└── README.md

