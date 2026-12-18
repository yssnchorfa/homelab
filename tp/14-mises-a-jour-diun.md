# TP — Mises à jour automatiques et alertes Diun

## Objectif
Garder le serveur à jour et être prévenu quand une image Docker a une nouvelle version.

## Procédure
1. Système : `sudo apt install -y unattended-upgrades`, puis `sudo dpkg-reconfigure -plow unattended-upgrades` (répondre Oui).
2. Simuler sans rien changer : `sudo unattended-upgrade --dry-run --debug`.
3. Créer `~/diun/` avec un fichier `.env` (sujet de notification, `chmod 600`, jamais publié) et le `compose.yml` du dossier `diun/`.
4. Démarrer : `docker compose up -d`.
5. Tester : `docker exec diun diun notif test`.

## Vérification
- La simulation se termine sans erreur (`BrokenCount=0`).
- La notification de test arrive sur le téléphone.

## Mettre à jour une application
`docker compose pull && docker compose up -d`
