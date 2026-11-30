# TP 05 — Accès à distance avec WireGuard (wg-easy)

**État :** 🔄 en cours

## Objectif
Joindre Nextcloud et Proxmox depuis n'importe où avec mon OS portable, à travers un tunnel chiffré **WireGuard**, en n'ouvrant **qu'un seul port** sur la box (UDP 51820).

Fichier : [`../wg-easy/compose.yml`](../wg-easy/compose.yml)

## Étapes prévues
1. **Vérifier l'IPv4 publique** : comparer l'adresse WAN de la box avec celle vue d'Internet.
2. **Installer wg-easy** (v15) dans srv-cloud :
   ```bash
   sudo mkdir -p /etc/docker/containers/wg-easy
   cd /etc/docker/containers/wg-easy
   # compose.yml (voir ../wg-easy/compose.yml)
   sudo docker compose up -d
   sudo docker compose ps
   ```
3. **Assistant web** sur `http://192.168.1.20:51821` : compte admin, hôte public, port 51820.
4. **Redirection de port** sur la box : UDP 51820 → 192.168.1.20:51820 (seule règle du homelab).
5. **Client OS portable** : tunnel partiel (IP autorisées `192.168.1.0/24`), import dans NetworkManager :
   ```bash
   sudo apt install -y wireguard-tools
   sudo nmcli connection import type wireguard file ~/Téléchargements/os-portable.conf
   ```
6. **Test depuis la 4G** : `sudo wg show`, `ping 192.168.1.20`, ouverture de Nextcloud et Proxmox.

## Blocage actuel : CGNAT
Le diagnostic de l'étape 1 a montré que la box est derrière un **CGNAT** : l'adresse WAN n'est pas une vraie IPv4 publique, donc aucune redirection de port n'est possible.
Pistes :
- demander une IPv4 publique « full-stack » au fournisseur d'accès (demande faite) ;
- sinon, une solution qui n'a pas besoin de port entrant.

## Vérifications prévues
| Vérification | Résultat attendu |
|---|---|
| `sudo wg show` (en 4G + VPN) | *latest handshake* récent |
| `ping 192.168.1.20` | Réponses OK |
| Nextcloud à distance | Accessible |
| Box > NAT | Une seule règle : UDP 51820 |
| VPN coupé | Nextcloud et Proxmox injoignables |

## 🛡️ Angle sécurité
- Surface d'attaque minimale : un seul port UDP ; WireGuard ne répond pas aux paquets non authentifiés.
- `INSECURE=true` seulement parce que l'interface web (51821) reste sur le réseau local ; ce port n'est jamais redirigé.
- Un client = un appareil ; un appareil perdu = client supprimé.
- Un fichier `.conf` client contient une clé privée : il n'est jamais partagé ni publié.

## Sources
- wg-easy — documentation v15 (wg-easy.github.io/wg-easy)
- WireGuard — Quick Start (wireguard.com)
- NetworkManager — import de connexions WireGuard
