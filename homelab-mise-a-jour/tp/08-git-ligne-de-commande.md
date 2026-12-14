# TP — Versionnement avec Git en ligne de commande

## Objectif
Versionner les fichiers de configuration et les publier sur un dépôt distant, par clé SSH.

## Prérequis
- Git installé
- Un compte sur une forge (GitHub)

## Procédure
1. Configurer l'identité : `git config --global user.name` et `user.email`.
2. Générer une clé SSH : `ssh-keygen -t ed25519`, puis ajouter la clé publique sur la forge.
3. Tester : `ssh -T git@github.com`.
4. Dans le dossier du projet : `git init -b main`.
5. Créer un `.gitignore` pour exclure les secrets (.env, données, certificats).
6. Cycle : `git add` → `git commit -m "..."` → `git push`.

## Vérification
- `git push` affiche `main -> main`
- Les fichiers apparaissent sur la forge, sans aucun secret

## Dépannage
- « Author identity unknown » : refaire `git config --global user.email`.
- Secret poussé par erreur : le retirer, changer le secret, nettoyer l'historique.
