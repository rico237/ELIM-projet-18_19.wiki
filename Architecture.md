# Description de l'architecture

## Collecte d'informations

***

L'application se veut d'afficher une liste de promotions à l'utilisateur afin de lui permettre de faire des économies. Avec le temps l'application se veut de n'afficher qu'une liste pertinente de promotions en fonction des lieux favoris de consommation de l'utilisateur. C'est à dire qu'avec le temps, l'application se veut capable d'identifier les lieux favoris d'un utilisateur et le notifier des promotions associer à ces lieux.
    

Pour ce faire, notre application devra récupérer la position GPS de l'utilisateur sur X temps, faire la moyenne de ces positions et stocker cette position dans notre base de donné avec un label. Ce label est obtenu grâce à l'API Google Places (Api nous permettant de récupérer une liste de lieux en fonction de coordonnées GPS).


D'autres informations peuvent être collectés tel que le type de promotions (catégorie du produit, commerce associé à cette promotion, ...) afin de proposer des promotions plus pertinente en fonction de son historique de navigation dans l'app. 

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