# TP 04 — Cloud perso Nextcloud avec Docker Compose

**Date :** 28/11/2026 · **Durée :** ~1 h · **État :** ✅ terminé

## Objectif
Héberger mon propre « Google Drive » : **Nextcloud** + base **MariaDB** + cache **Redis** dans la VM srv-cloud, accessible sur `http://192.168.1.20:8080` et synchronisé avec mon laptop.

Fichiers : [`../nextcloud/compose.yml`](../nextcloud/compose.yml) · [`../nextcloud/.env.example`](../nextcloud/.env.example)

## Étapes clés
1. **Secrets** : 3 mots de passe générés avec `openssl rand -base64 24`, rangés dans un gestionnaire de mots de passe et écrits dans un fichier `.env` protégé :
   ```bash
   mkdir -p ~/nextcloud && cd ~/nextcloud
   vim .env
   chmod 600 .env
   ```
2. **compose.yml** : 3 services (`app`, `db`, `redis`), volumes persistants, mots de passe lus depuis `.env`.
   ```bash
   docker compose config --quiet && echo OK
   docker compose up -d
   docker compose logs -f app
   docker exec -u www-data nextcloud-app php occ status
   ```
3. **Premiers réglages** : compte personnel séparé du compte admin, région téléphonique FR, tâches de fond en **cron** :
   ```bash
   docker exec -u www-data nextcloud-app php occ config:system:set default_phone_region --value=FR
   crontab -e
   # */5 * * * * docker exec -u www-data nextcloud-app php -f /var/www/html/cron.php
   ```
4. **Correction des avertissements** de la vue d'ensemble :
   ```bash
   docker exec -u www-data nextcloud-app php occ config:system:set maintenance_window_start --type=integer --value=1
   docker exec -u www-data nextcloud-app php occ maintenance:repair --include-expensive
   docker exec -u www-data nextcloud-app php occ db:add-missing-indices
   docker exec -u www-data nextcloud-app php occ db:add-missing-columns
   docker exec -u www-data nextcloud-app php occ db:add-missing-primary-keys
   ```
   + journal InnoDB passé à 256 Mo (`--innodb-log-file-size=256M` dans `compose.yml`).
5. **Synchronisation** du laptop avec le client Nextcloud Desktop (fichiers virtuels).
6. **Instantané** Proxmox `nextcloud-ok`.

## Vérifications
| Vérification | Commande / endroit | Résultat |
|---|---|---|
| Conteneurs | `docker compose ps` | app, db, redis « Up » ✔ |
| Installation | `php occ status` | `installed: true` ✔ |
| Accès web | `http://192.168.1.20:8080` | Page Nextcloud ✔ |
| Synchronisation | Fichier déposé sur le laptop | Visible dans Nextcloud ✔ |
| Tâches de fond | Paramètres de base | Cron actif ✔ |
| Persistance | `docker compose down` puis `up -d` | Fichiers toujours là ✔ |

## Problèmes rencontrés
| Problème | Solution |
|---|---|
| « Connection refused » au 1er démarrage | MariaDB pas encore prête : Nextcloud réessaie seul |
| `.env` invisible avec `ls -l` | Fichier caché : `ls -la` |
| Indentation YAML cassée au collage dans vim | `:set paste` avant de coller |
| Journal InnoDB trop petit (96 Mo) | `--innodb-log-file-size=256M` |

## 🛡️ Angle sécurité
- Nextcloud reste en HTTP **uniquement en local** : le port 8080 n'est jamais redirigé sur la box, l'accès distant passe par le VPN.
- Secrets dans `.env` (droits 600), jamais publiés ni capturés.
- Compte admin réservé à l'administration.
- Prochaine étape indispensable : sauvegardes (règle 3-2-1).
- Mises à jour : `docker compose pull && docker compose up -d`, une version majeure à la fois, après un instantané.

## Sources
- Nextcloud — image Docker officielle (github.com/nextcloud/docker)
- Nextcloud Admin Manual — Background jobs, occ, Maintenance window
- Docker Docs — Compose file reference
