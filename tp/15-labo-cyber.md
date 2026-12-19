# TP — Labo de cybersécurité isolé (Proxmox, VLAN, OPNsense, Kali, DVWA)

## Objectif
Monter un réseau de test isolé du réseau principal : un pare-feu OPNsense, une machine d'attaque Kali Linux et une cible volontairement vulnérable (DVWA), séparés du réseau local par un VLAN dédié.

## Architecture
- Hyperviseur Proxmox VE sur un PC de récupération.
- Switch administrable : VLAN 66 (labo) étiqueté sur le port de l'hyperviseur, VLAN 1 inchangé.
- VM OPNsense à deux cartes : WAN sur le réseau local, LAN sur le VLAN 66 (`10.66.0.0/24`, DHCP).
- VM Kali Linux et conteneur Debian (Docker + DVWA) dans le VLAN 66.

## Procédure
1. Installer Proxmox VE, puis activer l'option **VLAN aware** sur le pont `vmbr0`.
2. Créer le VLAN 66 sur le switch, l'étiqueter (Tagged) sur le port de l'hyperviseur, puis sauvegarder la configuration.
3. Créer la VM OPNsense (2 vCPU, 2 Go, 16 Go) avec deux cartes VirtIO : l'une sans VLAN (WAN), l'autre avec le tag 66 (LAN). Désactiver le pare-feu Proxmox sur ces cartes.
4. Installer OPNsense (UFS), assigner WAN et LAN, puis fixer l'adresse LAN `10.66.0.1/24` avec un serveur DHCP.
5. Décocher « Block RFC1918 » sur le WAN (il est sur un réseau privé), fixer son adresse en statique et créer la passerelle IPv4.
6. Autoriser l'administration par HTTPS depuis une seule machine (source en `/32`).
7. Ajouter une règle Source NAT (mode Hybrid) pour traduire `LAN net` vers l'adresse du WAN.
8. Créer la VM Kali (2 vCPU, 2 Go, 30 Go) avec le tag VLAN 66.
9. Ajouter une règle **Block** sur le LAN, placée au-dessus de la règle « Default allow », de `LAN net` vers le réseau local.
10. Créer un conteneur Debian non privilégié (Nesting et keyctl activés) avec le tag 66, puis :
    ```
    apt update && apt install -y docker.io
    docker run -d --name dvwa --restart unless-stopped -p 80:80 vulnerables/web-dvwa
    ```

## Vérification
- Depuis Kali : `ping 10.66.0.1` et `ping 1.1.1.1` répondent.
- Depuis Kali : un ping vers le réseau local est bloqué (100 % de perte).
- DVWA s'ouvre depuis Kali dans le navigateur.
- L'interface d'OPNsense reste accessible depuis le poste d'administration avec le pare-feu actif.

## Dépannage
| Symptôme | Cause | Solution |
|---|---|---|
| Internet inaccessible depuis le labo | Pas de traduction d'adresse (NAT) | Règle Source NAT manuelle |
| Interface web inaccessible | Règle WAN absente ou source sans `/32` | Désactiver provisoirement `pfctl -d`, corriger, `pfctl -e` |
| Installeur : RAM insuffisante | UFS en image live : 3 Go conseillés | Augmenter la RAM le temps de l'installation |

## Bonnes pratiques
- La cible vulnérable ne doit jamais être exposée sur le réseau local ni sur Internet.
- La sauvegarde de configuration du pare-feu contient des secrets : elle ne se publie jamais.
- Ne tester les outils d'attaque que sur son propre laboratoire.
