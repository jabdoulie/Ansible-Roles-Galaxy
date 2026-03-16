# Rôle `jabdoulie.drupal.drupal`

Ce rôle installe le CMS Drupal sur les hôtes cibles.

## Fonctionnalités

- Téléchargement de l'archive Drupal (`drupal_download_url`).
- Extraction dans `drupal_root_dir` (par défaut `/var/www/html/drupal`).
- Configuration des permissions sur les fichiers Drupal.
- Actuellement activé uniquement sur les systèmes Debian/Ubuntu pour éviter les conflits de paquets sur Rocky Linux.

