# Description de l'architecture

## Collecte d'informations

***



L'application se veut d'afficher une liste de commerces environnants en fonction de l'image d'un produit pris en photo par l'utilisateur. 
Pour ce faire, elle renvoie l'image capturé au serveur qui va utiliser l'api tensorflow de google qui regroupe un grand nombre de modele et d'algorithme de machine learning et de deep learning 
    


## Stockage & traitement des informations

***

### Stockage
Le stockage des données se fera par une solution open source de Backend As A Service : [Parse Plateform](https://parseplatform.org/#sdks) hébergé sur [heroku](https://www.heroku.com/).  
La solution Parse nous permet d'avoir un accès multi plateforme au données stockés dans une base de données NoSQL via MongoDB.  
Le serveur Parse est un serveur NodeJS classique avec une liste de fonctions déjà crées pour envoyer ou lire les données stockés.  
Elle possède l'avantage d'avoir des SDK pour tout type de plateforme (JavaScript, Android, iOs, etc.) et une documentation bien rédigé.

### Traitement
En plus de notre serveur Parse, nous aimerions ajouter un autre serveur NodeJS qui implémenterait la partie logique de notre application coté serveur. Il aurait pour but d'utiliser une librairie de machine learning afin de traiter la partie logique des données récolter, de déduire le comportement des utilisateur (heat map de lieux fréquenter pour y associer une position GPS et un label).

### Définition du vecteur : 
Récupération toutes les x secondes  
Position GPS : 
`{ latitude: number, longitude: number }`

### Retour à l'utilisateur
L'usager de l'application recevra des notifications lorsque de nouvelle promotions sont disponibles pour ces commerces "favoris" ainsi que ceux concernant ses habitudes de consommation (historique de navigation des promotions).  
Ainsi l'utilisateur pourra cliquer sur la notification et voir le détail précis de la promotion ainsi que des informations sur le commerce (lieu, nom de l'enseigne, etc).

### Choix technique de la plateforme
Nous avons décidé de créer une application android car l'ensemble de l'équipe est alaise face à son développement et pour sa facilitée d'accès aux capteurs GPS.