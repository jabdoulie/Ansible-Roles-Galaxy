## Collection `jabdoulie.drupal`

Cette collection Ansible automatise le déploiement du CMS **Drupal** sur des hôtes Linux
conteneurisés, testée sur :

- Ubuntu (conteneurs `client1`, `client2`)
- Rocky Linux (conteneurs `client3`, `client4`)

Elle est conçue pour être **idempotente** et **réutilisable**.

---

### Contenu de la collection

- **Rôle `web`**
  - Installe Apache et PHP.
  - Active et démarre Apache sur les systèmes de type Debian (Ubuntu).
  - Installe Apache/MariaDB sur Rocky (services non démarrés dans ce contexte conteneurisé).

- **Rôle `db`**
  - Installe MariaDB et les bindings Python nécessaires (`python3-pymysql` ou `python3-PyMySQL` selon l’OS).
  - Dans un environnement non conteneurisé : création de la base et de l’utilisateur Drupal (via `community.mysql`).
  - Dans les conteneurs Docker d’évaluation : ces tâches sont skippées pour éviter les erreurs de service non démarré.

- **Rôle `drupal`**
  - Télécharge et extrait Drupal dans `{{ drupal_root_dir }}` (par défaut `/var/www/html/drupal`).
  - Règle les permissions (`www-data` sur Ubuntu, `apache` sur Rocky).
  - Actuellement **activé uniquement sur Ubuntu/Debian** pour éviter les conflits de paquets `curl` sur Rocky.

- **Playbook d’exemple**
  - `playbooks/example-deploy-drupal.yml` : déploie la pile complète sur les groupes `ubuntu` et `rocky`.

---

### Prérequis

- Ansible (2.15+ recommandé) installé dans un conteneur de contrôle (service `ansible` du `docker-compose.yaml`).
- Accès SSH aux hôtes cibles :
  - Inventaire similaire à :

    ```ini
    [ubuntu]
    client1 ansible_host=client1 ansible_user=root ansible_python_interpreter=/usr/bin/python3
    client2 ansible_host=client2 ansible_user=root ansible_python_interpreter=/usr/bin/python3

    [rocky]
    client3 ansible_host=client3 ansible_user=root ansible_python_interpreter=/usr/bin/python3
    client4 ansible_host=client4 ansible_user=root ansible_python_interpreter=/usr/bin/python3
    ```

- Python 3 disponible sur les cibles.
- Collection `community.mysql` installée si tu actives la création de base/utilisateur hors Docker.

---

### Variables principales

Fichiers `defaults` :

- `roles/web/defaults/main.yml` :
  - `drupal_web_service` : nom du service web (`apache2` ou `httpd`).
  - `drupal_web_packages` : liste des paquets web/PHP.

- `roles/db/defaults/main.yml` :
  - `drupal_db_service` : `mysql` (Debian) ou `mariadb` (RedHat).
  - `drupal_db_packages` : `mariadb-server` + paquet PyMySQL adapté à l’OS.
  - `drupal_db_name`, `drupal_db_user`, `drupal_db_password`.

- `roles/drupal/defaults/main.yml` :
  - `drupal_root_dir` : chemin d’installation (par défaut `/var/www/html/drupal`).
  - `drupal_download_url` : archive Drupal à télécharger.
  - `drupal_system_user`, `drupal_system_group`.

Tu peux les surcharger dans ton playbook ou via `group_vars/host_vars`.

---

### Exemple d’utilisation (playbook)

```yaml
---
- name: Exemple de déploiement Drupal sur Ubuntu et Rocky
  hosts: ubuntu,rocky
  become: true

  collections:
    - jabdoulie.drupal

  roles:
    - role: jabdoulie.drupal.web
    - role: jabdoulie.drupal.db
    - role: jabdoulie.drupal.drupal
```

Exécution depuis le conteneur `ansible` en développement :

```bash
cd /root/projet
ANSIBLE_COLLECTIONS_PATHS=/root/projet/collections:/usr/share/ansible/collections \
ansible-playbook -i inventaire collections/ansible_collections/jabdoulie/drupal/playbooks/example-deploy-drupal.yml
```

---

### Résultats de tests

- **Ubuntu (`client1`, `client2`)**
  - Apache installé et démarré.
  - Drupal déployé dans `/var/www/html/drupal`.
  - Accès HTTP :
    - `curl -I http://client1` → `HTTP/1.1 200 OK`
    - `curl -I http://client2` → `HTTP/1.1 200 OK`

- **Rocky (`client3`, `client4`)**
  - Paquets Apache (`httpd*`) et MariaDB installés (`mariadb-*`).
  - Tâches spécifiques Drupal skippées (conflit `curl` dans ce container d’évaluation).

---

### Installation de la collection (depuis Galaxy)

Une fois publiée sur Ansible Galaxy, la collection pourra être installée avec :

```bash
ansible-galaxy collection install jabdoulie.drupal
```

Puis utilisée dans vos playbooks :

```yaml
collections:
  - jabdoulie.drupal
```

---

### Test depuis Galaxy

Après installation de la collection depuis Galaxy, vous pouvez la tester avec un playbook minimal, par exemple `test-galaxy.yml` :

```yaml
---
- name: Test collection jabdoulie.drupal depuis Galaxy
  hosts: ubuntu,rocky
  become: true

  collections:
    - jabdoulie.drupal

  roles:
    - role: jabdoulie.drupal.web
    - role: jabdoulie.drupal.db
    - role: jabdoulie.drupal.drupal
```

Puis en exécutant :

```bash
ansible-playbook -i inventaire test-galaxy.yml
```

