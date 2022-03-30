# Welcome to the NaoWebsite wiki!

## But du projet
Ce projet à pour but de refaire le site web du projet Nao.

Actuellement l'adresse du site est `www.cartes-nao.com`

Ce site à pour but de pouvoir :
* gérer différents comptes utilisateur
* générer des cartes (une carte est composée d'une image et d'un QR code qui doit être lisible pour NAO)
* sauvegarder les cartes de l'utilisateur

## Technos utilisés
* Front en `Reactjs`
* Back en `nodejs`
* Database en `Mysql`

## Lancer le projet
### A la racine du projet dans `NaoWebsite/`: 
- Lancer les dockers avec la commande `docker compose up` (qui lance les dockers pour phpmyadmin & la base de donnée mysql)

### Dans le dossier `nao_backend`: 
- Tapper la commande `yarn start` pour lancer le back

Une fois ces commandes faite vous avez accès à : 
- `phpmyadmin` à cette url : [Phpmyadmin](http://localhost:8080/index.php?route=/database/structure&server=1&db=test-nao)
- `Swagger` (la documentation du back) à cette url : [Swagger](http://localhost:5001/api-docs/#/)


### Dans le dossier `nao_website`:
- Tapper la commande `yarn start` pour lancer le front

Une fois cette commande faite le site web se lance dans votre navigateur à l'adresse [Site web](http://localhost:3000/)