# Homelab

Serveur personnel auto-hébergé, monté dans le cadre de ma formation
TSSR (systèmes, réseaux, cybersécurité). Virtualisation Proxmox,
services conteneurisés Docker, accès distant sécurisé par VPN.

## Infrastructure 
![Schéma de l'infrastructure](infrastructure.png)


## Services

| Service | Rôle |
|---|---|
| WireGuard (wg-easy) | VPN d'accès distant |
| Nginx Proxy Manager | Reverse proxy + HTTPS (Let's Encrypt) |
| AdGuard Home | DNS local + filtrage |
| Vaultwarden | Gestionnaire de mots de passe |
| Nextcloud | Cloud de fichiers |
| Proxmox Backup Server | Sauvegardes des machines virtuelles |
| DDNS Cloudflare | Mise à jour de l'IP publique |

## Sécurité

- Accès distant uniquement par VPN ; seul le VPN est exposé sur Internet
- HTTPS via Nginx Proxy Manager et Let's Encrypt (défi DNS Cloudflare)
- DNS local filtrant (AdGuard Home)
- Connexion SSH par clé uniquement, connexion root désactivée
- Double authentification sur les comptes sensibles
- Services placés sur un réseau Docker dédié derrière le reverse proxy
- Sauvegarde nocturne avec Proxmox Backup Server, restauration testée
- Secrets exclus du dépôt (.gitignore)
- Détection d'intrusion et blocage automatique (CrowdSec)

## Travaux pratiques

- Mise en place d'un VPN WireGuard (acces distant)
- Deploiement de Nextcloud (cloud auto-heberge)
- Ajout d'un disque de stockage (LVM-Thin)
- Configuration d'un switch manage HP V1910
- Deploiement d'AdGuard Home
- Reverse proxy HTTPS (Nginx Proxy Manager + Vaultwarden)
- Supervision externe (Healthchecks + ntfy) et DDNS
- Versionnement avec Git en ligne de commande

- Sauvegarde et restauration avec Proxmox Backup Server
- Réveil et extinction automatiques du serveur de sauvegarde
- Durcissement SSH et double authentification
- Isolation des services derrière le reverse proxy
- Détection et blocage avec CrowdSec
- Mises à jour automatiques et alertes Diun
- Laboratoire de cybersécurité isolé (Proxmox, VLAN, OPNsense, Kali, DVWA)

Ce dépôt s'enrichit au fur et à mesure.
