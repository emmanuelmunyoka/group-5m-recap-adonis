[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Iho4Q29d)
# 📌 Kadea Task Manager

Kadea Task Manager est une application web développée avec **AdonisJS**, conçue comme projet pédagogique pour la **Kadea Academy**.  
Elle permet la **gestion de tâches collaborative**, avec système d’authentification, attribution et invitation des utilisateurs par email.  

---

## 🚀 Fonctionnalités principales

- 👤 **Gestion des utilisateurs**  
  - Création de compte par invitation  
  - Rôles : `admin` et `user`  
  - Activation / désactivation de compte  

- 📩 **Invitations**  
  - Envoi d’une invitation par email (admin uniquement)  
  - Génération d’un lien d’activation avec token  
  - Suivi des invitations (utilisées, expirées)  

- ✅ **Gestion des tâches**  
  - CRUD complet : créer, lire, mettre à jour, supprimer  
  - Statuts : `pending`, `in_progress`, `done`  
  - Attribution de tâche à un utilisateur  
  - Notification par email lors d’une attribution  

- 📊 **Tableau de bord**  
  - Liste des tâches  
  - Filtrage par statut et utilisateur assigné  

---

## 🗂️ Modélisation

Le projet repose sur trois entités principales :  
- **Users** : créateurs et assignés de tâches  
- **Tasks** : créées et attribuées à des utilisateurs  
- **Invitations** : utilisées pour créer un compte  

👉 [📖 Voir le MLD (dbdiagram)](https://dbdiagram.io/d/Tasks-manager-Model-68dfe03dd2b621e42228fc4b)  

---

## 🎨 Design & Maquettes

L’interface de référence respecte la **charte graphique de Kadea Academy**.  
Les maquettes incluent :  
- Connexion / activation de compte  
- Dashboard des tâches  
- Détail / édition d’une tâche  
- Gestion des utilisateurs et invitations  

👉 [🎨 Voir la maquette UI](lien_vers_maquette)  

---

## ⚙️ Installation & Déploiement

### 1️⃣ Cloner le repo
```bash
git clone https://github.com/kadea-academy/kadea-task-manager.git
cd kadea-task-manager
```

### 2️⃣ Installer les dépendances
```bash
npm install
```

### 3️⃣ Créer la base de données
PostgreSQL (par défaut) :  
```sql
CREATE DATABASE kadea_task_manager;
```

### 4️⃣ Configurer l’environnement
Créer un fichier `.env` avec :  
```env
PORT=3333
APP_KEY=xxxx
NODE_ENV=development

DB_CONNECTION=pg
PG_HOST=127.0.0.1
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=postgres
PG_DB_NAME=kadea_task_manager

SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USERNAME=xxxx
SMTP_PASSWORD=xxxx
```

### 5️⃣ Lancer les migrations
```bash
node ace migration:run
```

### 6️⃣ Démarrer le serveur en mode développement
```bash
npm run dev
```

---

## 🌿 Workflow Git

Pour contribuer au projet, suivez ces règles :  

1. **Créer une branche pour votre fonctionnalité**  
   ```bash
   git checkout -b feature/nom-fonctionnalite
   ```

2. **Développer votre fonctionnalité**  
   - Implémentez la tâche  
   - Vérifiez que tout fonctionne en local  

3. **Commiter vos changements**  
   ```bash
   git add .
   git commit -m "feat: ajout de la fonctionnalité X"
   ```

4. **Pousser votre branche**  
   ```bash
   git push origin feature/nom-fonctionnalite
   ```

5. **Créer une Pull Request (PR)** vers la branche `develop`.  
   - Un autre apprenant ou formateur validera vos changements avant fusion.  

---

## 🧑‍💻 Contribution

- **Prenez les tâches dans les issues du projet** pour contribuer de manière organisée.  
- Ouvrez des **issues** pour proposer des améliorations ou signaler des bugs.  
- Ajoutez des **pull requests** avec des nouvelles fonctionnalités.  
- Les étudiants sont encouragés à :  
  - Ajouter des commentaires sur les tâches  
  - Gérer les pièces jointes  
  - Implémenter un système de tags ou catégories  

---

## 📜 Licence

Ce projet est distribué sous licence **MIT**.  
© 2025 [Kadea Academy](https://kadea.academy)  