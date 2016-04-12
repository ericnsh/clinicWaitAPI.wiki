#### <code>GET</code> /clinics/:id

Permet d'afficher la clinique à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatif**

`latitude`  la latitude de la position à partir de laquelle on cherche une clinique.   
`longitude` la longitude de la position à partir de laquelle on cherche une clinique.   
ces paramètres permettrons de déterminer la distance entre la clinique et la position

Exemple d'URLs   
`/clinics/ChIJqzGsQjuRuEwRaDqGFTslk_0?latitude=46.7752097&longitude=-71.30325359999999`   
sans localisation : `/clinics/ChIJqzGsQjuRuEwRaDqGFTslk_0`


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
  "waiting": {
    "id": "d98dd8d3-ad59-46f9-9047-e6bd02461825",
    "clinic": {
      "id": "ChIJyxtkGGKWuEwRrfgllCcFA3I",
      "name": "Dermapure",
      "address": "#230, 1035 Avenue Wilfrid-Pelletier, Ville de Québec, QC G1W 0C5, Canada",
      "phone_number": "(418) 800-7643",
      "location": {
        "lat": 46.7692218,
        "lng": -71.3036752
      },
      "waitings": 3
    },
    "user": {
      "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa",
      "name": "Yvon Lessoigné"
    },
    "timestamp": "2016-04-12T20:11:40.888Z",
    "ranking": 3
  }
}
```