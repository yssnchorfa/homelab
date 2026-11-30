# 🧪 Homelab — Yassine Chorfa

Mon laboratoire à la maison, monté en parallèle de ma formation **TSSR** (Technicien supérieur systèmes et réseaux) à l'AFIP Villeurbanne.
Objectif : pratiquer sur de vraies machines ce que j'apprends en cours (virtualisation, Linux, Docker, réseau, sécurité) et documenter chaque étape comme en entreprise.

> Projet démarré en novembre 2026 · toujours en cours

---

## 🖥️ Matériel

| Élément | Détail |
|---|---|
| Serveurs | 5 PC HP Elite 8200 SFF recyclés (Intel Core i5-2500, 8 Go DDR3, HDD 500 Go) |
| Switch | HP V1910-24G manageable (configuration par câble console) |
| Poste d'administration | Laptop Windows + OS portable Ubuntu sur SSD externe |
| Accès Internet | Box FAI (routeur, DHCP) |

## 🗺️ Architecture

Schéma et plan d'adressage : [docs/schema-reseau.md](docs/schema-reseau.md)

```mermaid
flowchart LR
    Internet((Internet)) -->|UDP 51820 uniquement| Box[Box FAI<br>192.168.1.1]
    Box --- PC1[PC1 « pve »<br>Proxmox VE<br>192.168.1.10]
    PC1 --- VM[VM srv-cloud<br>Ubuntu Server + Docker<br>192.168.1.20]
    VM --- NC[Nextcloud<br>MariaDB + Redis]
    VM --- WG[WireGuard<br>wg-easy]
    Laptop[Laptop / OS portable] -. VPN .-> WG
```

## 🛠️ Ce que j'ai réalisé

| TP | Sujet | État |
|---|---|---|
| [TP 01](docs/TP01-preparer-les-pc-et-le-bios.md) | Préparer les PC HP et le BIOS (VT-x, VT-d, rallumage auto) | ✅ |
| [TP 02](docs/TP02-installer-proxmox-ve.md) | Installer Proxmox VE, IP fixe, dépôts de mise à jour | ✅ |
| [TP 03](docs/TP03-vm-ubuntu-ssh-docker.md) | VM Ubuntu Server, SSH par clé, mots de passe interdits, Docker | ✅ |
| [TP 04](docs/TP04-nextcloud-docker-compose.md) | Cloud perso Nextcloud + MariaDB + Redis en Docker Compose | ✅ |
| [TP 05](docs/TP05-vpn-wireguard.md) | Accès à distance par VPN WireGuard (wg-easy) | 🔄 en cours |

Fichiers de déploiement :
- [`nextcloud/compose.yml`](nextcloud/compose.yml) + [`nextcloud/.env.example`](nextcloud/.env.example)
- [`wg-easy/compose.yml`](wg-easy/compose.yml)

## 🛡️ Choix de sécurité

- **Un seul port ouvert sur la box** : UDP 51820 (WireGuard). Proxmox, Nextcloud et l'interface wg-easy ne sont joignables que depuis le réseau local ou par le VPN.
- **SSH par clé ed25519**, connexion par mot de passe et compte root interdits.
- **Secrets séparés de la configuration** : mots de passe dans un fichier `.env` (droits 600), jamais publiés.
- **Comptes séparés** : compte admin réservé à l'administration, compte personnel au quotidien.
- **Instantanés Proxmox** avant chaque gros changement pour pouvoir revenir en arrière.
- **Mises à jour** : dépôt Proxmox No-Subscription, `apt upgrade`, `docker compose pull`.

## 🔜 Prochaines étapes

- [ ] Finaliser le VPN (contournement du CGNAT de la box)
- [ ] Sauvegardes automatiques du cloud vers un 2ᵉ serveur (règle 3-2-1)
- [ ] VLAN sur le switch HP pour séparer les réseaux
- [ ] Cluster Proxmox avec un 2ᵉ PC
- [ ] Nouveaux services : photos (Immich), films (Jellyfin), IA locale (Ollama)
- [ ] Lab TSSR sur les PC restants

## 📚 Compétences mises en œuvre

Proxmox VE · Ubuntu Server · Debian · SSH · Docker / Docker Compose · Nextcloud · MariaDB · Redis · WireGuard · NAT / redirection de port · adressage IPv4 · BIOS / UEFI · cron · sécurisation des accès
