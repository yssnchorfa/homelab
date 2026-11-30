# TP 02 — Installer Proxmox VE sur le serveur

**Date :** 28/11/2026 · **Durée :** ~1 h · **État :** ✅ terminé

## Objectif
Transformer PC1 en hyperviseur **Proxmox VE** (type 1, basé sur Debian) : IP fixe, administration depuis le navigateur du laptop, mises à jour actives.

## Étapes clés
1. **Clé d'installation** : ISO Proxmox VE 9.3 écrite avec Rufus en **mode DD**.
2. **Démarrage** sur la clé : `F9` > USB (EFI).
3. **Installation** :
   - Système de fichiers **ext4** (ZFS demande trop de RAM avec 8 Go)
   - Pays France, fuseau Europe/Paris, clavier French
   - Hostname `pve.homelab.lan`, IP **192.168.1.10/24**, passerelle et DNS 192.168.1.1
4. **Administration web** : `https://192.168.1.10:8006` (certificat auto-signé, connexion root / Linux PAM).
5. **Mises à jour gratuites** : désactivation des dépôts *enterprise* (pve et ceph), ajout du dépôt **No-Subscription**, puis *Upgrade* et redémarrage.

## Vérifications
| Vérification | Commande / endroit | Résultat attendu |
|---|---|---|
| Accès web | `https://192.168.1.10:8006` | Page de connexion |
| Réseau | `ping 192.168.1.10` | Réponses sans perte |
| Version | `pveversion` | `pve-manager/9.3…` |
| Virtualisation | `grep -c vmx /proc/cpuinfo` | Un nombre > 0 |
| Mises à jour | pve > Mises à jour > Rafraîchir | Plus d'erreur |

## Problèmes rencontrés
| Problème | Solution |
|---|---|
| Installeur graphique lancé sans souris | Souris branchée (ou mode *Terminal UI*) |
| Erreur rouge `apt-get update` (401) | Dépôts enterprise désactivés, dépôt No-Subscription ajouté |

## 🛡️ Angle sécurité
- L'interface Proxmox (8006) n'est **jamais** exposée sur Internet : à distance, uniquement par le VPN.
- Mot de passe root long et unique, rangé dans un gestionnaire de mots de passe.
- À activer : double authentification (Centre de données > Permissions > Deux facteurs).
- Mises à jour régulières pour les correctifs de sécurité.

## Sources
- Proxmox VE Administration Guide — Installation, Package Repositories
- Rufus — rufus.ie
