#### <code>POST</code> /waitings

Permet d'ajouter un nouveau patient dans les files d'attente

###### Entrée

>Token d'authentification nécessaire

** Paramètres d'entrée ** 

`place_id` identifiant unique de la clinique dans laquelle on souhaite s'enregistrer

###### Sortie
Exemple:

```JSON
{
    "waiting_id" : "12345"
    "place_id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
    "name": "Clinique Santé Voyage à Québec",
    "vicinity": "3165 Chemin Saint-Louis, Ville de Québec",
    "distance": "2.2 km",
    "location": {
          "lat": 46.7562665,
          "lng": -71.29487639999999
     },
    "user_id" : "53ec1ea2d7121fe77d8c37b8",
    "user_name" : "John Smith",
    "ranking" : 17
}
```
#### <code>GET</code> /waitings/:id

Permet d'afficher l'enregistrement dans la file d'attente à l'id demandé.

###### Entrée

>Token d'authentification nécessaire

** Aucun paramètre ** 

###### Sortie
Exemple:

```JSON
{
    "waiting_id" : "12345",
    "place_id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
    "name": "Clinique Santé Voyage à Québec",
    "vicinity": "3165 Chemin Saint-Louis, Ville de Québec",
    "distance": "2.2 km",
    "location": {
          "lat": 46.7562665,
          "lng": -71.29487639999999
     },
    "user_id" : "53ec1ea2d7121fe77d8c37b8",
    "user_name" : "John Smith",
    "ranking" : 17
}
```

#### <code>DELETE</code> /waitings/:id

Permet de supprimer l'enregistrement dans la file d'attente correspondant à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

** Aucun paramètres ** 

###### Sortie
Exemple:

L'enregistrement n'est plus dans la file d'attente.

```JSON
{
    "message": "waiting deleted successfully."
}
```