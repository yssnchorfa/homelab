# TP — Sauvegarde et restauration avec Proxmox Backup Server

## Objectif
Sauvegarder la VM principale sur une autre machine et prouver qu'elle se restaure.

## Prérequis
- Un serveur dédié aux sauvegardes (192.168.1.12) et un serveur de secours (192.168.1.11)

## Procédure
1. Installer Proxmox Backup Server et activer le dépôt « No-Subscription ».
2. Créer le datastore :
   `proxmox-backup-manager datastore create backup /mnt/datastore/backup`
3. Créer un compte dédié `pve@pbs` avec le rôle DatastoreBackup.
4. Sur Proxmox VE : Datacenter > Storage > Add > Proxmox Backup Server (avec l'empreinte).
5. Planifier la sauvegarde à 02:00 en mode Snapshot.
6. Rétention : 7 jours, 4 semaines, 3 mois. Garbage Collection et Verify chaque semaine.

## Restauration
1. Restaurer la dernière sauvegarde sur le serveur de secours, avec l'option « Unique ».
2. Déconnecter la carte réseau avant de démarrer (évite un conflit d'adresse IP).
3. Démarrer, vérifier les conteneurs (`docker ps -a`), puis supprimer la VM de test.

## Vérification
- Tâche « TASK OK » et sauvegarde visible dans le datastore
- La VM restaurée démarre
