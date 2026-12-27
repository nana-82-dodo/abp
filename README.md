# Africa Business Pocket 0.1
## Mise en ligne avec Termux et GitHub
Créez d'abord sur github.com un dépôt public vide nommé `abp`.

    termux-setup-storage
    pkg update && pkg install git gh unzip
    mkdir -p ~/abp && cd ~/abp
    unzip ~/storage/downloads/abp.zip
    gh auth login
    gh auth setup-git
    git init -b main
    git config user.name "VOTRE_PSEUDO"
    git config user.email "VOTRE_EMAIL"
    git add . && git commit -m "Version 0.1"
    git remote add origin https://github.com/VOTRE_PSEUDO/abp.git
    git push -u origin main

Sur GitHub : Settings > Pages > Deploy from a branch > main > / (root) > Save.
Ouvrez https://VOTRE_PSEUDO.github.io/abp/ dans Chrome, puis menu > Installer l'application.

## Mettre à jour
Dans sw.js, passez abp-v1 à abp-v2, puis : git add . && git commit -m "Mise à jour" && git push
## Tests
Ajouter un produit, un client, vendre à crédit, encaisser, envoyer le reçu, sauvegarder, restaurer, ouvrir en mode avion.
## Limites
Effacer les données de Chrome efface les données de l'application : sauvegardez souvent. Un produit par vente.
Pas encore de devis ni d’agenda. Mise à jour : unzip -o puis git add, commit et push.
