# TP — Configuration d'un switch managé (HP V1910-24G)

## Objectif
Réinitialiser et configurer un switch managé d'occasion : accès admin, IP de gestion, interface web.

## Prérequis
- Câble console (RJ45 vers DB9/USB)
- Un logiciel de console série

## Procédure
1. Brancher le câble console entre le PC et le port console du switch.
2. Ouvrir la console série à 38400 bauds.
3. Au démarrage, entrer dans le menu de boot pour ignorer la configuration existante (reset).
4. Passer en mode étendu, créer un utilisateur admin et son mot de passe.
5. Autoriser les accès web et telnet pour cet utilisateur (niveau administrateur).
6. Attribuer une IP de gestion sur l'interface VLAN 1 (ex. 192.168.1.2/24) et une route par défaut.
7. Sauvegarder la configuration.

## Vérification
- Connexion à l'interface web du switch via son IP de gestion
- Les ports et VLAN sont visibles

## Dépannage
- Mot de passe oublié : passer par le menu de boot pour ignorer la config.
- Accès web refusé : vérifier que le service web est activé pour l'utilisateur admin.
