#  MyClin — Plateforme web de gestion hospitalière

> Application web full-stack **PHP / MySQL** qui relie **patients**, **médecins** et **administrateurs** d'un établissement de santé : prise de rendez-vous en ligne, dossiers médicaux numériques, gestion des comptes et publication d'actualités.

![PHP](https://img.shields.io/badge/PHP-7%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-PDO-4479A1?logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

---

##  Présentation

**MyClin** est le site d'un centre hospitalier universitaire fictif (le *CHU de Béjaïa*). Il numérise trois parcours qui, dans beaucoup d'établissements, passent encore par le téléphone ou le papier :

1. **Le patient** crée son compte avec sa fiche de santé, consulte les actualités de l'hôpital et réserve un rendez-vous avec le médecin de son choix.
2. **Le médecin** voit la liste des patients qui ont pris rendez-vous avec lui, puis crée et met à jour leur **dossier médical** (compte rendu, facteurs de risque, n° d'assurance maladie).
3. **L'administrateur** gère les comptes patients et médecins et publie des **articles** (avec image) affichés sur la page d'accueil.

Le projet a été réalisé en 2022 dans un cadre universitaire, sans framework : routage, authentification, sessions, accès aux données et interface sont écrits à la main en PHP natif.

---

##  Fonctionnalités

###  Espace patient
- **Inscription** avec une fiche de santé complète : identité, n° de CNI, sexe, taille, poids, âge, téléphone, catégorie de pathologie (respiratoire, digestive, cardiovasculaire, autre) et description libre.
- **Connexion / déconnexion** sécurisées par session.
- **Prise de rendez-vous** en ligne : choix de la date et du médecin, avec des règles métier :
  - une date passée est refusée ;
  - un patient ne peut avoir qu'un rendez-vous à la fois ;
  - une journée déjà prise est signalée comme **saturée**.
- Accès protégé : un visiteur non connecté qui clique sur *Rendez-vous* est renvoyé vers la page de connexion.

###  Espace médecin
- **Inscription** avec spécialité (généraliste, spécialiste, cardiovasculaire…), e-mail et présentation.
- **Tableau de bord** : la liste des patients ayant un rendez-vous avec ce médecin (jointure `rendezvous` ⋈ `patients`).
- **Dossier médical** de chaque patient :
  - création : date de consultation, n° d'assurance maladie, informations pouvant influencer les soins, compte rendu ;
  - modification : formulaire pré-rempli avec les données existantes.

###  Back-office administrateur
- Connexion à un espace d'administration dédié.
- **Gestion des patients** : liste et suppression.
- **Gestion des médecins** : liste (avec e-mail) et suppression.
- **CMS d'articles** : publication d'un article avec **upload d'image** (JPEG/PNG vérifié, renommé par horodatage), modification et suppression.

###  Vitrine publique
- Page d'accueil avec **carrousel d'images** (défilement automatique toutes les 3 s et navigation manuelle, en JavaScript natif).
- Présentation de l'hôpital et de ses services (chirurgie, maternité, vaccination).
- **Articles dynamiques** chargés depuis la base, avec une page de détail.
- **Animations au défilement** avec la bibliothèque AOS, pied de page complet (services, contact, réseaux sociaux).
- Page d'aiguillage **« Se connecter en tant que : Docteur / Administrateur / Patient »** avec effets néon animés en CSS.

---

##  Parcours utilisateurs

```mermaid
flowchart LR
    A[Accueil<br/>acceuilDM.php] --> W[Choix du profil<br/>welcome.php]
    W --> P[Login patient]
    W --> D[Login médecin]
    W --> AD[Login admin]

    P --> RDV[Prise de rendez-vous]
    RDV -->|crée| DB[(MySQL)]

    D --> LP[Mes patients]
    LP --> ADM[Ajouter un dossier médical]
    LP --> MDM[Modifier un dossier médical]
    ADM --> DB
    MDM --> DB

    AD --> GP[Gérer les patients]
    AD --> GD[Gérer les médecins]
    AD --> GA[Publier / modifier / supprimer<br/>des articles]
    GA --> DB
    DB -->|articles| A
```

---

##  Architecture technique

| Couche | Technologies |
|---|---|
| **Back-end** | PHP natif : sessions, PDO, requêtes préparées |
| **Base de données** | MySQL (5 tables relationnelles) |
| **Front-end** | HTML5, CSS3 (animations, flexbox, néon), JavaScript natif |
| **Bibliothèques** | Bootstrap 5, AOS (*Animate On Scroll*), Font Awesome, Google Fonts |

### Bonnes pratiques mises en œuvre
-  **Mots de passe hachés** avec `password_hash()` et vérifiés avec `password_verify()` (bcrypt).
-  **Requêtes préparées PDO** pour l'inscription, la connexion, les rendez-vous et les dossiers médicaux.
-  **Échappement des saisies** avec `htmlspecialchars()` contre l'injection de HTML.
-  **Contrôle d'accès par session** pour les pages réservées (`securityAction.php`, `securityActionAdmin.php`).
-  **Séparation logique / vue** : la logique des formulaires est dans `action/`, les barres de navigation réutilisables dans `includes/`.
-  **Upload contrôlé** : vérification du type MIME et nom de fichier unique pour les images d'articles.

### Modèle de données

```mermaid
erDiagram
    PATIENTS ||--o{ RENDEZVOUS : "réserve"
    DOCTORS  ||--o{ RENDEZVOUS : "reçoit"
    PATIENTS ||--o| DOSSIERMEDIC : "possède"

    PATIENTS {
        int id PK
        string pseudo
        string pwd "haché"
        string firstname
        string lastname
        string num_cni
        string sexe
        float height
        float weight
        int age
        string num
        string sickness
        text explication
    }
    DOCTORS {
        int id PK
        string pseudo
        string pwd "haché"
        string firstname
        string lastname
        string num_cni
        string sexe
        string email
        string type "spécialité"
        string num
        text comment
    }
    RENDEZVOUS {
        int idDoctor FK
        int idPatient FK
        string firstname
        string lastname
        string number
        date date
    }
    DOSSIERMEDIC {
        int idpatient FK
        string firstname
        string lastname
        date dateCons
        string NumAM
        text infoRisque
        text Compterendu
    }
    ARTICLES {
        int id PK
        string title
        text description
        string imageName
    }
```

---

##  Structure du projet

```
Web-Site-Project/
├── acceuilDM.php          # Page d'accueil publique (carrousel, services, articles)
├── acceuilDM.css / .js    # Styles et carrousel de l'accueil
├── welcome.php            # Choix du profil de connexion
├── plus.php               # Détail d'un article
│
├── inscription.php        # Inscription patient
├── Login.php              # Connexion patient
├── rendezVous.php         # Prise de rendez-vous (+ rendezvous.css)
│
├── inscriptiondoc.php     # Inscription médecin
├── Logindoc.php           # Connexion médecin
├── index.php              # Tableau de bord médecin : ses patients
├── ajouterDossierMed.php  # Création d'un dossier médical
├── modifierDossierMed.php # Modification d'un dossier médical
│
├── action/                # Logique métier
│   ├── database.php       # Connexion PDO + démarrage de session
│   ├── signupAction*.php  # Inscription patient / médecin
│   ├── loginAction*.php   # Authentification patient / médecin
│   ├── securityAction.php # Garde d'accès
│   └── logoutAction.php
│
├── admin/                 # Back-office
│   ├── LoginAdmin.php     # Connexion administrateur
│   ├── membres.php        # Liste / suppression des patients
│   ├── list.php           # Liste / suppression des médecins
│   ├── publierArticle.php # Publication d'un article avec image
│   ├── articles.php       # Gestion des articles
│   └── modifierArticle.php, suppr*.php, ...
│
├── includes/              # Barres de navigation réutilisables
└── images/                # Visuels (carrousel, fonds, icônes)
```

---

## Installation locale

### Prérequis
- PHP 7.4 ou plus récent, avec l'extension `pdo_mysql`
- MySQL ou MariaDB
- Un serveur local (XAMPP, WAMP, MAMP, ou le serveur intégré de PHP)

### 1. Cloner le dépôt
```bash
git clone https://github.com/AliAzou01/Web-Site-Project.git
cd Web-Site-Project
```

### 2. Créer la base de données
```sql
CREATE DATABASE myclin CHARACTER SET utf8;
USE myclin;

CREATE TABLE patients (
  id INT AUTO_INCREMENT PRIMARY KEY,
  pseudo VARCHAR(50) UNIQUE, pwd VARCHAR(255),
  lastname VARCHAR(100), firstname VARCHAR(100), num_cni VARCHAR(50),
  sexe VARCHAR(10), height FLOAT, weight FLOAT, age INT,
  num VARCHAR(20), sickness VARCHAR(50), explication TEXT
);

CREATE TABLE doctors (
  id INT AUTO_INCREMENT PRIMARY KEY,
  pseudo VARCHAR(50) UNIQUE, pwd VARCHAR(255),
  lastname VARCHAR(100), firstname VARCHAR(100), num_cni VARCHAR(50),
  sexe VARCHAR(10), email VARCHAR(150), type VARCHAR(50),
  num VARCHAR(20), comment TEXT
);

CREATE TABLE rendezvous (
  id INT AUTO_INCREMENT PRIMARY KEY,
  idDoctor INT, idPatient INT,
  firstname VARCHAR(100), lastname VARCHAR(100),
  number VARCHAR(20), date DATE
);

CREATE TABLE dossiermedic (
  id INT AUTO_INCREMENT PRIMARY KEY,
  idpatient INT, firstname VARCHAR(100), lastname VARCHAR(100),
  dateCons DATE, NumAM VARCHAR(50), infoRisque TEXT, Compterendu TEXT
);

CREATE TABLE articles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255), description TEXT, imageName VARCHAR(255)
);
```

### 3. Configurer la connexion
Remplacez la chaîne de connexion PDO par vos propres paramètres dans `action/database.php` **et** dans les pages qui ouvrent leur propre connexion (`index.php`, `rendezVous.php`, `ajouterDossierMed.php`, `modifierDossierMed.php` et les fichiers de `admin/`) :
```php
$bdd = new PDO('mysql:host=localhost;dbname=myclin;charset=utf8', 'utilisateur', 'mot_de_passe');
```

### 4. Les images
Le code charge les visuels depuis un dossier `image/` : renommez `images/` en `image/`, ou adaptez les chemins.

### 5. Lancer le site
```bash
php -S localhost:8000
```
Ouvrez ensuite <http://localhost:8000/acceuilDM.php>.

---

## Pistes d'amélioration

Le projet est une base fonctionnelle. Pour l'amener vers un niveau production, voici les prochaines étapes :

- **Configuration** : centraliser la connexion dans un seul fichier, lu depuis des variables d'environnement (`.env`), sans identifiants dans le dépôt.
- **Sécurité** :
  - stocker les comptes administrateur en base, avec un mot de passe haché ;
  - protéger toutes les actions d'administration (suppression, modification) par une vérification de session ;
  - ajouter des jetons CSRF aux formulaires et des requêtes `POST` pour les suppressions ;
  - échapper tout l'affichage (`plus.php`) et paramétrer toutes les requêtes SQL.
- **Rôles** : distinguer clairement les sessions patient et médecin, et limiter le dossier médical au médecin traitant.
- **Rendez-vous** : gérer des créneaux horaires par médecin plutôt qu'une saturation par journée.
- **Architecture** : passer à une structure MVC ou à un framework (Laravel, Symfony) et ajouter des tests automatisés.
- **UX** : interface responsive unifiée, recherche d'articles fonctionnelle, notifications par e-mail des rendez-vous.

---

##  Auteur

**Ali Azou** — [@AliAzou01](https://github.com/AliAzou01)

Projet universitaire de développement web (2022).
