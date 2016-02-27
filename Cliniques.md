#### <code>GET</code> /clinics/:id

Permet d'afficher la clinique à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètre**

###### Sortie
Exemple:

```JSON
{
    "place_id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
    "name": "Clinique Santé Voyage à Québec",
    "vicinity": "3165 Chemin Saint-Louis, Ville de Québec",
    "distance": "2.2 km",
    "waitings" : 17,
    "location": {
          "lat": 46.7562665,
          "lng": -71.29487639999999
     }
}
```



#### <code>POST</code> clinics/:id/waitings

Permet d'ajouter un nouveau patient dans les files d'attente de la clinique spécifiée

###### Entrée

>Token d'authentification nécessaire

** Paramètres d'entrée ** 

`user_id` id de l'utilisateur à s'ajouter à la file d'attente

###### Sortie
Exemple:

```JSON
{
    "waiting_id" : "12345",
    "place_id" : "ChIJqzGsQjuRuEwRaDqGFTslk_0",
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
