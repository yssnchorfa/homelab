# TP — Isoler les services derrière le reverse proxy

## Objectif
Accéder aux applications uniquement en HTTPS, sans port publié.

## Procédure
1. `docker network create proxy`
2. Ajouter Nginx Proxy Manager et chaque application au réseau `proxy`.
3. Dans Nginx Proxy Manager, viser le nom du conteneur et son port interne.
4. Tester en HTTPS, puis supprimer le bloc `ports` de l'application.

## Vérification
- L'adresse HTTPS répond
- L'ancien accès direct par IP et port ne répond plus
