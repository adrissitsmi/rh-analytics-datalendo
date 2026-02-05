# 📊 Projet RH Analytics – SQL (PostgreSQL)

## 👤 Contexte du projet

Ce projet simule une mission réelle de Data Analyst SQL au sein de l’entreprise fictive **DataLendo**, pour le compte du service Ressources Humaines (RH).

L’objectif est d’exploiter des données RH afin de fournir des indicateurs clés, des analyses de performance et des insights décisionnels utiles à la direction RH.

Ce projet est conçu pour démontrer mes compétences en :

- SQL avancé (PostgreSQL)
- Analyse de données RH
- Structuration de projet data
- Traduction de besoins business en requêtes analytiques

---

## 🎯 Objectifs business

Le service RH souhaite :

- Comprendre l’évolution des effectifs
- Identifier les départements à risque (turnover)
- Évaluer la performance des employés
- Analyser la rétention par cohorte d’embauche
- Disposer d’un tableau de bord RH exploitable

👉 15 questions business ont été posées par le manager RH et résolues exclusivement avec SQL.

---

## 🗄️ Données utilisées

Le projet repose sur 4 tables principales, fournies au format CSV :

### 1️⃣ `employes`
Informations individuelles des employés.

| Colonne          | Description                 |
|------------------|-----------------------------|
| id_employe (PK)  | Identifiant unique          |
| nom, prenom      | Nom et prénom               |
| poste            | Titre du poste              |
| departement_id   | Clé étrangère vers département |
| date_embauche    | Date d'embauche             |
| date_depart      | Date de départ (le cas échéant) |
| salaire          | Salaire annuel              |

---

### 2️⃣ `departements`
Référentiel des départements.

| Colonne             | Description                |
|---------------------|----------------------------|
| id_departement (PK) | Identifiant unique         |
| nom_departement     | Nom du département         |
| manager             | Nom du manager             |
| budget              | Budget annuel              |

---

### 3️⃣ `performances`
Évaluations trimestrielles de performance.

| Colonne               | Description              |
|-----------------------|--------------------------|
| id_performance (PK)   | Identifiant unique       |
| id_employe (FK)       | Référence vers employé   |
| date_evaluation       | Date de l’évaluation     |
| score                 | Score de performance     |
| objectifs_atteints    | Objectifs atteints (bool) |

---

### 4️⃣ `turnover`
Historique des départs d’employés.

| Colonne        | Description                          |
|----------------|--------------------------------------|
| id_depart (PK) | Identifiant unique                   |
| id_employe     | Référence vers l’employé             |
| date_depart    | Date de départ                       |
| type_depart    | Volontaire / Involontaire           |
| anciennete     | Ancienneté au moment du départ (en années) |

---

## 🧠 Transformations & enrichissement des données

Pour rendre les données exploitables, plusieurs colonnes dérivées ont été créées :

### 📌 Colonnes calculées

- **Ancienneté** : durée entre la date d’embauche et aujourd’hui (ou date de départ)
- **Cohorte d’embauche** : année d’entrée dans l’entreprise
- **Score moyen** : moyenne des scores de performance par employé
- **Catégorie de performance :**
  - Faible (< 60)
  - Moyenne (60–80)
  - Élevée (> 80)

Ces transformations permettent une analyse temporelle, comparative et stratégique.

---

## 📊 Analyses réalisées

Les questions business suivantes ont été traitées avec des requêtes SQL documentées :

✅ Effectif actuel  
✅ Turnover global et par département  
✅ Répartition des départs (volontaire / involontaire)  
✅ Salaire moyen par département  
✅ Employés à forte ancienneté  
✅ Performance moyenne par département  
✅ Top 10 des employés les plus performants  
✅ Employés en difficulté  
✅ Rétention par cohorte d’embauche  
✅ Départements qui recrutent le plus  
✅ Employés sans feedback récent  
✅ Segmentation des performances  
✅ Tableau KPI RH par département et cohorte  

Toutes les analyses sont réalisées via des requêtes SQL, sans outil de visualisation.

---

## 📈 Exemples de KPIs produits

| KPI                             | Description |
|---------------------------------|-------------|
| Effectif par département        | Nombre d’employés |
| Salaire moyen                   | Moyen des salaires par département |
| Score de performance moyen      | Moyenne des scores |
| Ancienneté moyenne              | Ancienneté moyenne par cohorte |
| Turnover par type               | Volontaire vs involontaire |
| Rétention par cohorte           | % d’employés restants par cohorte |

---

## 💡 Insights & recommandations RH

À partir des analyses, plusieurs recommandations ont été formulées :

- 🛡️ Mettre en place des plans de rétention pour les employés à forte ancienneté
- 📊 Auditer les départements à turnover élevé
- 💬 Renforcer les processus de feedback et d’évaluation
- 💰 Adapter les politiques salariales selon la performance
- 🚀 Améliorer l’onboarding des nouvelles cohortes

---

## 🛠️ Outils & technologies

- 🐘 **PostgreSQL** – Requêtes analytiques avancées  
- 🧑‍💻 **VS Code** – Environnement de travail  
- 📊 Concepts SQL utilisés :  
  - CTE (Common Table Expressions)  
  - JOINs  
  - Agrégations  
  - Fonctions analytiques (WINDOW)

---

## 👨‍💻 Auteur

**Abdesselam Drissi**  
Data Analyst | SQL | Power BI | Excel  
Formateur Data – +15 000 apprenants formés

---

## ✅ Pourquoi ce projet est pertinent pour un recruteur ?

✔ Cas métier réaliste  
✔ SQL avancé et structuré  
✔ Démarche analytique claire  
✔ Capacité à générer des insights business  
✔ Projet directement exploitable en entreprise

---
