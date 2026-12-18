# TP — CrowdSec : détection et blocage des attaques

**Durée :** ~1 h · **État :** ✅ terminé

## Objectif
Bannir automatiquement les adresses IP qui attaquent le serveur (force brute SSH, attaques web sur le reverse proxy).

## Principe
| Rôle | Composant | Fonction |
|---|---|---|
| Détecteur | CrowdSec | Lit les journaux et repère les comportements d'attaque |
| Bloqueur | Bouncer firewall iptables | Applique les bannissements dans le pare-feu |

```
Attaquant → SSH / Nginx Proxy Manager → journaux → CrowdSec (décision : bannir)
                                                        ↓
                                   Bouncer → iptables → IP bloquée
```

## Prérequis
- Réseau Docker `proxy` et ports fermés (TP 06), Nginx Proxy Manager en service.
- Le port 8080 est déjà utilisé : l'API locale de CrowdSec est déplacée sur 8085.

## Procédure

### 1. Installer le moteur
```bash
curl -s https://install.crowdsec.net | sudo sh
sudo apt install -y crowdsec
```

### 2. Déplacer l'API locale sur 8085
```bash
sudo vim /etc/crowdsec/config.yaml                    # api > server > listen_uri: 127.0.0.1:8085
sudo vim /etc/crowdsec/local_api_credentials.yaml     # url: http://127.0.0.1:8085
sudo systemctl restart crowdsec
sudo cscli lapi status                                # → You can successfully interact with Local API (LAPI)
```

### 3. Lire les journaux de Nginx Proxy Manager
```bash
sudo cscli collections install crowdsecurity/linux crowdsecurity/nginx-proxy-manager
sudo mkdir -p /etc/crowdsec/acquis.d
sudo vim /etc/crowdsec/acquis.d/npm.yaml
```
```yaml
filenames:
  - /home/<utilisateur>/npm/data/logs/*.log
labels:
  type: nginx-proxy-manager
```

### 4. Installer le bloqueur (bouncer)
```bash
sudo apt install -y crowdsec-firewall-bouncer-iptables
sudo vim /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
```
Vérifier `api_url: http://127.0.0.1:8085/` et activer la chaîne `DOCKER-USER` pour protéger aussi les conteneurs :
```yaml
iptables_chains:
  - INPUT
  - DOCKER-USER
```
```bash
sudo systemctl restart crowdsec crowdsec-firewall-bouncer
sudo cscli bouncers list      # → bouncer « valid »
sudo cscli metrics            # → lignes de journaux lues
```

### 5. Tester
```bash
sudo cscli decisions add --ip 192.0.2.1 --duration 5m   # adresse réservée à la documentation
sudo cscli decisions list
sudo cscli decisions delete --ip 192.0.2.1
```

## Vérifications
- `cscli lapi status` : API joignable.
- `cscli bouncers list` : bouncer valide.
- `cscli decisions list` : l'IP de test apparaît puis disparaît.

## Dépannage
| Problème | Cause | Solution |
|---|---|---|
| Le service ne démarre pas | Port 8080 déjà pris | `listen_uri: 127.0.0.1:8085` dans les deux fichiers |
| Aucune ligne lue | Mauvais chemin de journaux | Vérifier `filenames` dans `npm.yaml` |
| Conteneurs non protégés | `DOCKER-USER` commenté | Décommenter la chaîne et redémarrer le bouncer |

## À retenir
CrowdSec détecte, le bouncer bloque. L'API reste sur `127.0.0.1`.
