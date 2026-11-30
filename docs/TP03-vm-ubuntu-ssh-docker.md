# TP 03 — VM Ubuntu Server, SSH par clé et Docker

**Date :** 28/11/2026 · **Durée :** ~1 h · **État :** ✅ terminé

## Objectif
Créer la VM **srv-cloud** (Ubuntu Server, 192.168.1.20), s'y connecter en SSH par clé, interdire les mots de passe et installer Docker. Cette VM héberge Nextcloud (TP 04) et WireGuard (TP 05).

## Configuration de la VM
| Réglage | Valeur | Pourquoi |
|---|---|---|
| ID / nom | 100 / srv-cloud | Nom clair |
| ISO | Ubuntu Server 26.04 (téléchargée par URL dans Proxmox) | Pas besoin de clé USB |
| Agent QEMU | coché | Proxmox voit l'IP, arrêt propre, sauvegardes cohérentes |
| Disque | 64 Go sur local-lvm | Agrandissable plus tard |
| CPU | 2 cœurs, type `host` | Performances du i5 |
| RAM | 4096 Mo | Suffisant pour Nextcloud + WireGuard |
| Réseau | vmbr0, VirtIO | Même réseau que la box |

Installation : IP fixe 192.168.1.20/24, LVM sans chiffrement, volume `/` agrandi au maximum (~62 Go), serveur OpenSSH installé, aucun snap.

## Commandes principales
```bash
# Mise à jour et agent QEMU
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl start qemu-guest-agent
```

```powershell
# Sur le laptop : créer une clé SSH et l'envoyer sur le serveur
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <utilisateur>@192.168.1.20 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

```bash
# Interdire les mots de passe et le compte root en SSH
echo -e "PasswordAuthentication no\nPermitRootLogin no" | sudo tee /etc/ssh/sshd_config.d/01-homelab.conf
sudo systemctl restart ssh
sudo sshd -T | grep -i passwordauthentication   # → passwordauthentication no

# Installer Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker <utilisateur>
docker run hello-world
```

Le fichier commence par `01-` : SSH garde le premier réglage lu, et lit les fichiers par ordre alphabétique.

Fin du TP : démarrage automatique de la VM avec le serveur, lecteur CD vidé, instantané **base-docker**.

## Vérifications
| Vérification | Commande | Résultat attendu |
|---|---|---|
| IP de la VM | Proxmox > VM 100 > Résumé | 192.168.1.20 |
| SSH par clé | `ssh <utilisateur>@192.168.1.20` | Connexion sans mot de passe |
| Mot de passe interdit | `sudo sshd -T \| grep -i passwordauthentication` | `no` |
| Docker | `docker run hello-world` | « Hello from Docker! » |
| Disque | `df -h /` | ~60 Go |

## Problèmes rencontrés
| Problème | Solution |
|---|---|
| `/` ne faisait que 31 Go | Volume LVM agrandi (ou `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`) |
| Mot de passe refusé dans la console Proxmox | Mot de passe en lettres et chiffres, puis passage en SSH |

## 🛡️ Angle sécurité
- La clé privée ne quitte jamais le laptop ; seule la clé publique est sur le serveur.
- Mot de passe et root interdits en SSH : bloque les attaques par force brute.
- Les ports publiés par Docker contournent UFW : la protection vient de la box, où un seul port est ouvert.
- Un instantané avant chaque gros changement = retour arrière garanti.
