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
| DDNS Cloudflare | Mise à jour de l'IP publique |

## Securite

- Acces distant uniquement par VPN ; aucun service expose sur Internet
- HTTPS via Nginx Proxy Manager et Let's Encrypt (defi DNS Cloudflare)
- DNS local filtrant (AdGuard Home)
- Connexion SSH par cle uniquement
- Secrets exclus du depot (.gitignore)

## Travaux pratiques

- Mise en place d'un VPN WireGuard (acces distant)
- Deploiement de Nextcloud (cloud auto-heberge)
- Ajout d'un disque de stockage (LVM-Thin)
- Configuration d'un switch manage HP V1910
- Deploiement d'AdGuard Home
- Reverse proxy HTTPS (Nginx Proxy Manager + Vaultwarden)
- Supervision externe (Healthchecks + ntfy) et DDNS
- Versionnement avec Git en ligne de commande

Ce depot s'enrichit au fur et a mesure.
