# 🗺️ Schéma réseau et plan d'adressage

## Schéma

```mermaid
flowchart TB
    Internet((Internet))
    Box[Box FAI<br>192.168.1.1<br>routeur · DHCP · NAT]
    Switch[Switch HP V1910-24G]
    PC1[PC1 « pve »<br>Proxmox VE 9<br>192.168.1.10]
    VM[VM 100 srv-cloud<br>Ubuntu Server<br>192.168.1.20]
    NC[Nextcloud :8080<br>+ MariaDB + Redis]
    WG[wg-easy<br>UDP 51820 · web 51821]
    PC2[PC2 — cluster / services]
    PC5[PC5 — sauvegardes]
    Laptop[Laptop d'administration]
    OSP[OS portable Ubuntu]

    Internet -->|UDP 51820 seulement| Box
    Box --- Switch
    Switch --- PC1
    Switch -.-> PC2
    Switch -.-> PC5
    Switch --- Laptop
    PC1 --- VM
    VM --- NC
    VM --- WG
    OSP -. tunnel VPN depuis l'extérieur .-> WG
```

Traits pleins : en place · pointillés : prévu.

## Plan d'adressage

| Machine | Rôle | Adresse IP | Accès |
|---|---|---|---|
| Box FAI | Routeur, DHCP, accès Internet | 192.168.1.1 | interface web de la box |
| PC1 « pve » | Hyperviseur Proxmox VE | 192.168.1.10 (fixe) | `https://192.168.1.10:8006` |
| VM « srv-cloud » | Ubuntu Server + Docker (Nextcloud, WireGuard) | 192.168.1.20 (fixe) | `ssh <utilisateur>@192.168.1.20` |
| Laptop | Poste d'administration | DHCP | — |
| OS portable (SSD) | Accès à distance par VPN | DHCP | — |

Les adresses fixes sont choisies en dehors de la plage distribuée par le DHCP de la box pour éviter les conflits.

## Ports utilisés

| Port | Service | Exposé sur Internet ? |
|---|---|---|
| 8006/tcp | Interface Proxmox | ❌ non |
| 22/tcp | SSH srv-cloud | ❌ non |
| 8080/tcp | Nextcloud | ❌ non (VPN uniquement) |
| 51821/tcp | Interface web wg-easy | ❌ non |
| 51820/udp | WireGuard | ✅ seul port redirigé par la box |
