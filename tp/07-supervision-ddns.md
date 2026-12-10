# TP — Supervision externe (Healthchecks + ntfy) et DDNS

## Objectif
Être alerté si le serveur tombe, et garder le domaine à jour quand l'IP publique change.

## Prérequis
- Accès Internet sortant
- Un service de notification (ntfy) et un compte de supervision (Healthchecks)

## Procédure
1. Créer un check (période + délai de grâce).
2. Sur le serveur, envoyer un ping régulier via une tâche cron.
3. Relier le check à une notification pour recevoir l'alerte.
4. Déployer un conteneur DDNS avec un jeton limité, qui met l'IP à jour automatiquement.

## Vérification
- Couper le ping : l'alerte « Down » arrive
- Le relancer : le check repasse « Up »

## Dépannage
- Pas d'alerte : vérifier la fréquence du cron et le délai de grâce.
- DDNS : vérifier que le jeton a le droit de modifier le DNS.
