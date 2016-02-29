#### <code>GET</code> /clinics/:id

Permet d'afficher la clinique à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatif**

`latitude`  la latitude de la position à partir de laquelle on cherche une clinique.   
`longitude` la longitude de la position à partir de laquelle on cherche une clinique.   
ces paramètres permettrons de déterminer la distance entre la clinique et la position

Exemple d'URLs   
avec localisation `/clinics/ChIJqzGsQjuRuEwRaDqGFTslk_0?latitude=46.7752097&longitude=-71.30325359999999`   
sans localisation `/clinics/ChIJqzGsQjuRuEwRaDqGFTslk_0`


###### Sortie
Exemple:

```JSON
{
  "id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
  "name": "Clinique Santé Voyage à Québec",
  "address": "3165 Chemin Saint-Louis, Ville de Québec, QC G1W 4R4, Canada",
  "phone_number": "(418) 681-0167",
  "location": {
    "lat": 46.7562665,
    "lng": -71.29487639999999
  },
  "waitings": 0,
  "distance": "2.2 km"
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
  "id" : "123456789"
  "clinic_id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
  "name": "Clinique Santé Voyage à Québec",
  "address": "3165 Chemin Saint-Louis, Ville de Québec, QC G1W 4R4, Canada",
  "phone_number": "(418) 681-0167",
  "location": {
    "lat": 46.7562665,
    "lng": -71.29487639999999
  },
  "waitings": 0,
  "distance": "2.2 km",
  "user_id" : "53ec1ea2d7121fe77d8c37b8",
  "user_name" : "John Smith",
  "ranking" : 17
}
```