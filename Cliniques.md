#### <code>GET</code> /clinics/:id

Permet d'afficher la clinique à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètres**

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
