# TP — Durcissement SSH et double authentification

## Objectif
Limiter les conséquences d'un mot de passe volé.

## Procédure
1. Activer la double authentification (TOTP) sur GitHub, Proxmox VE et Proxmox Backup Server,
   et conserver les codes de secours hors ligne.
2. Vérifier la connexion par clé : `ssh -o PasswordAuthentication=no utilisateur@192.168.1.20`
3. Créer `/etc/ssh/sshd_config.d/00-durcissement.conf` :

       PermitRootLogin no
       PasswordAuthentication no
       KbdInteractiveAuthentication no
       PubkeyAuthentication yes

4. `sudo sshd -t` puis `sudo systemctl restart ssh`, en gardant une session ouverte.

## Vérification
- `sudo sshd -T | grep -Ei "permitroot|passwordauth"` affiche `no`
