# TP — Accès distant par VPN WireGuard

## Objectif
Accéder aux services du homelab depuis l'extérieur, de façon chiffrée,
sans exposer aucun service directement sur Internet.

## Contexte
wg-easy (interface web pour WireGuard) déployé en conteneur Docker.
Un seul port ouvert sur la box : UDP 51820.

## Prérequis
- Docker et Docker Compose
- Un nom de domaine pointant vers l'IP publique (ex. exemple.com)
- Redirection du port UDP 51820 de la box vers le serveur

## Procédure
1. Créer un enregistrement DNS `vpn` (type A) en mode « DNS only » (le VPN est en UDP).
2. Déployer wg-easy en Docker (Host = vpn.exemple.com, admin sur le port 51821 en local).
3. Créer un client, récupérer sa configuration ou son QR code.
4. Sur le client : installer WireGuard, importer la configuration ou scanner le QR.
5. Activer le tunnel.

## Vérification
- `nslookup vpn.exemple.com` renvoie bien l'IP publique
- Tunnel actif : les services internes sont accessibles
- Test réussi en 4G, hors du réseau local

## Dépannage
- Pages qui ne chargent pas en 4G : réduire le MTU du tunnel à 1280.
- Aucune connexion : vérifier la redirection UDP 51820 et le DNS en « DNS only ».
