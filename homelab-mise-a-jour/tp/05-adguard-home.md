# TP — DNS local et filtrage (AdGuard Home)

## Objectif
Fournir un DNS local qui bloque publicités et traqueurs pour tout le réseau.

## Prérequis
- Docker et Docker Compose
- Le port 53 libre sur l'hôte

## Procédure
1. Libérer le port 53 (désactiver l'écoute du résolveur système : DNSStubListener=no).
2. Déployer AdGuard Home en Docker (port 53 + interface d'admin).
3. Lancer l'assistant : interface web, serveur DNS, compte administrateur.
4. Ajouter des listes de blocage.
5. Faire pointer les appareils (ou le DHCP de la box) vers l'IP d'AdGuard comme DNS.

## Vérification
- `nslookup google.com <IP_AdGuard>` répond
- Un domaine publicitaire renvoie 0.0.0.0

## Dépannage
- Port 53 déjà pris : vérifier que le résolveur système ne l'écoute plus.
- Plus d'Internet si AdGuard est éteint : prévoir un DNS de secours.
