# TP 01 — Préparer les PC HP et le BIOS

**Date :** 28/11/2026 · **Durée :** ~45 min · **État :** ✅ terminé

## Objectif
Remettre en service un PC HP Elite 8200 d'occasion et régler son BIOS pour qu'il puisse faire tourner des machines virtuelles (Proxmox) et redémarrer seul après une coupure de courant. Ce PC devient le serveur **PC1**.

## Matériel
- 5 × HP Elite 8200 SFF : Intel Core i5-2500 (4 cœurs, 3,3 GHz), 8 Go DDR3, HDD 500 Go
- Écran (adaptateur VGA → HDMI, le 8200 n'a que VGA et DisplayPort), clavier USB filaire

## Étapes clés
1. **Vérifier le matériel** sous Windows (Gestionnaire des tâches > Performance) : processeur, RAM, disque, et la ligne *Virtualisation* → elle était **désactivée**.
2. **Activer la virtualisation** : `F10` > Sécurité > Sécurité du système
   - Technologie de virtualisation (VT-x) = Activé
   - Virtualization Technology Directed I/O (VT-d) = Activé
3. **Rallumage automatique** : Avancé > Options de mise sous tension > *Après une panne de courant* = Marche
4. **Enregistrer**, puis couper complètement l'alimentation 10 s : sur les HP, VT-x n'est réellement actif qu'après une coupure complète.

## Vérifications
| Vérification | Résultat attendu |
|---|---|
| Matériel | i5-2500, ~8 Go, disque détecté |
| Virtualisation (F10) | VT-x = Enabled |
| Test de coupure | Le PC se rallume seul |

## Inventaire
| PC | RAM | Emplacements libres | Rôle prévu |
|---|---|---|---|
| PC1 | 2 × 4 Go | 2 | Serveur Proxmox principal |
| PC2 | — | — | Proxmox 2 (cluster) + services |
| PC5 | — | — | Sauvegardes |

Les PC en 2 × 4 Go peuvent passer à 24 Go en ajoutant 2 × 8 Go sans rien retirer.

## Problèmes rencontrés
| Problème | Solution |
|---|---|
| Pas de clavier au départ (le BIOS ne se règle qu'au clavier filaire) | Clavier USB emprunté |
| Virtualisation désactivée par défaut | Activation de VT-x et VT-d + coupure complète |

## 🛡️ Angle sécurité
- Les disques viennent d'un ancien propriétaire : leurs données sont effacées à l'installation de Proxmox.
- Possibilité d'ajouter un mot de passe BIOS pour verrouiller les réglages.
- Un inventaire à jour (RAM, rôle, numéro de série) est la base de la gestion de parc.

## Sources
- HP — Computer Setup (F10) Utility Guide, HP Compaq Elite 8200
- Proxmox VE — System Requirements
