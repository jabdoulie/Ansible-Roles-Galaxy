# Rôle `jabdoulie.drupal.db`

Ce rôle prépare la base de données MariaDB utilisée par Drupal.

## Fonctionnalités

- Installation de MariaDB et des dépendances Python (PyMySQL) adaptées à l'OS.
- Dans un environnement classique (hors Docker) :
  - Création de la base de données Drupal.
  - Création de l'utilisateur Drupal avec les privilèges nécessaires.
- Dans les conteneurs d'évaluation :
  - Les tâches de création de base/utilisateur sont skippées pour éviter les erreurs de connexion au service.

