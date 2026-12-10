# TP — Ajout d'un disque de stockage (LVM-Thin)

## Objectif
Ajouter un disque à Proxmox en LVM-Thin, puis fournir un volume à une VM.

## Prérequis
- Un disque libre détecté par Proxmox

## Procédure
1. Vérifier le disque : `lsblk`.
2. Dans Proxmox, créer un volume LVM-Thin sur le disque.
3. Ajouter un disque virtuel à la VM, pris sur ce stockage LVM-Thin.
4. Dans la VM, repérer le disque (`lsblk`), le formater en ext4 avec un label.
5. Le monter via `/etc/fstab` (option `nofail`) sur un point de montage (ex. /srv/data).

## Vérification
- `df -h` montre le volume monté
- Les données survivent à un redémarrage

## Dépannage
- Disque non monté au boot : vérifier la ligne fstab (label, option nofail).
- Disque absent dans la VM : vérifier qu'il est bien attaché en SCSI.
