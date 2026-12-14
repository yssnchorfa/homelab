# TP — Reverse proxy HTTPS (Nginx Proxy Manager + Vaultwarden)

## Objectif
Exposer les services en HTTPS avec un certificat valide, sans ouvrir de port sur la box.

## Prérequis
- Docker et Docker Compose
- Un nom de domaine géré par un fournisseur compatible (défi DNS)

## Procédure
1. Déployer Nginx Proxy Manager (ports 80, 443, 81 pour l'admin).
2. Créer un certificat Let's Encrypt par défi DNS (jeton d'API limité au domaine) : aucun port à ouvrir.
3. Déployer Vaultwarden (il exige le HTTPS).
4. Dans AdGuard, créer une réécriture DNS locale (ex. vault.exemple.com vers l'IP du serveur).
5. Créer un Proxy Host : domaine, cible le port interne, activer Force SSL et Websockets.

## Vérification
- https://vault.exemple.com s'ouvre avec le cadenas
- Le certificat est valide

## Dépannage
- Erreur d'empreinte / certificat : refaire le défi DNS avec un jeton limité au domaine.
- Service non joignable : vérifier le port interne et la réécriture DNS.
