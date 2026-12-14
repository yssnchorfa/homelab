# TP — Serveur de sauvegarde allumé seulement la nuit

## Objectif
Économiser l'électricité.

## Prérequis
- Wake on LAN activé dans le BIOS

## Procédure
1. Sur le serveur de sauvegarde : `ethtool -s eno1 wol g`, rendu permanent par une ligne
   `post-up` dans `/etc/network/interfaces`.
2. Sur le serveur principal, réveil à 01:50 (cron) :
   `50 1 * * * /usr/bin/wakeonlan AA:BB:CC:DD:EE:FF`
3. Sur le serveur de sauvegarde, extinction à 04:00 (cron) :
   `0 4 * * * /usr/sbin/shutdown -h now`

## Vérification
- Le serveur s'allume à distance avec `wakeonlan`
- Une sauvegarde est datée de la nuit
