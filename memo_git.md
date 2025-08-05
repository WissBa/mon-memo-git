# Mémo Git Complet

## Status – Voir l’état du dépôt

bash
git status

## Diff – Voir les différences

Voir les modifications non encore ajoutées :
git diff

Voir les modifications déjà ajoutées (staged) :
git diff --staged

## Add – Ajouter des fichiers à l’index (staging)

Ajouter un fichier spécifique :
git add <nom_du_fichier>

Ajouter tous les fichiers modifiés :
git add .

## Commit – Enregistrer les modifications

Créer un commit avec un message :
git commit -m "Message du commit"

Commit automatique des fichiers suivis :
git commit -a -m "Message du commit"

## Log – Afficher l’historique des commits

Affichage classique :
git log

Affichage condensé (une ligne par commit) :
git log --oneline

Avec graphe et toutes les branches :
git log --oneline --graph --all


## Push – Envoyer les modifications sur le dépôt distant

Pousser la branche actuelle 
git push origin <nom_branche>

Exemple :
git push origin main


## Pull – Récupérer les modifications du dépôt distant

Tirer les modifications depuis la branche distante :
git pull origin <nom_branche>

Exemple :
git pull origin main


## Clone – Cloner un dépôt distant

Cloner un dépôt :
git clone <url_du_depot>

Exemple :
git clone https://github.com/mon-utilisateur/mon-projet.git

