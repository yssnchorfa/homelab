# TP — Cloud de fichiers auto-hébergé (Nextcloud)

## Objectif
Héberger ses fichiers sur son propre serveur et y accéder de partout.

## Prérequis
- Docker et Docker Compose
- Reverse proxy recommandé pour le HTTPS

## Procédure
1. Créer le dossier et le compose.yml de Nextcloud (image officielle, base de données, volume de données).
2. Démarrer : `docker compose up -d`.
3. Ouvrir l'interface web et créer le compte administrateur.
4. (Optionnel) placer Nextcloud derrière le reverse proxy pour un accès HTTPS par nom de domaine.
5. Installer le client de synchronisation sur le PC et le mobile.

## Vérification
- L'interface s'ouvre, le compte administrateur fonctionne
- Un fichier déposé se synchronise entre les appareils

## Dépannage
- Message « domaine non fiable » : ajouter le domaine dans `trusted_domains`.
- Accès hors réseau local : passer par le VPN ou le reverse proxy.
