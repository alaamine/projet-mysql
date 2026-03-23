# 🗃️ Base de données MySQL

> Projet réalisé en 2024 à **Supinfo Paris**

## 📋 Description

Projet d'initiation aux bases de données relationnelles avec MySQL. Création d'une base de données complète, insertion de données et interrogation via des requêtes SQL.

## 🎯 Objectifs

- Créer une base de données et des tables sous MySQL
- Insérer et mettre à jour des données
- Écrire des requêtes SQL simples et avancées
- Utiliser des jointures et des fonctions d'agrégation

## 🛠️ Technologies utilisées

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)

## 📂 Structure du projet

```
projet-mysql/
├── creation/
│   └── create_tables.sql    # Création de la base et des tables
├── donnees/
│   └── insert_data.sql      # Insertion des données
├── requetes/
│   ├── select_basiques.sql  # SELECT, WHERE, ORDER BY
│   └── jointures_agregats.sql # JOIN, COUNT, SUM, GROUP BY
└── README.md
```

## 💡 Exemples de requêtes

```sql
-- Sélection avec filtre et tri
SELECT nom, prenom, salaire
FROM employes
WHERE salaire > 2000
ORDER BY salaire DESC;

-- Jointure entre deux tables
SELECT e.nom, d.nom_departement
FROM employes e
JOIN departements d ON e.id_departement = d.id;

-- Agrégation par département
SELECT d.nom_departement, COUNT(e.id) AS nb_employes, AVG(e.salaire) AS salaire_moyen
FROM employes e
JOIN departements d ON e.id_departement = d.id
GROUP BY d.nom_departement;
```

## 🔍 Ce que j'ai appris

- Syntaxe SQL complète (DDL, DML, DQL)
- Gestion des contraintes (PRIMARY KEY, FOREIGN KEY, NOT NULL)
- Jointures INNER JOIN, LEFT JOIN
- Fonctions d'agrégation : COUNT, SUM, AVG, MIN, MAX

---

*Projet académique — Supinfo Paris 2024*
