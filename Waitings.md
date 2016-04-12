#### <code>GET</code> /waitings/:id

Permet d'afficher l'enregistrement dans la file d'attente à l'id demandé.

###### Entrée

>Token d'authentification nécessaire

** Aucun paramètre ** 

###### Sortie
Exemple:

```JSON
{
  "waiting": {
    "id": "e9bd3e56-3745-481c-881f-68ba645c50ff",
    "clinic": {
      "id": "ChIJyxtkGGKWuEwRrfgllCcFA3I",
      "name": "Dermapure",
      "address": "#230, 1035 Avenue Wilfrid-Pelletier, Ville de Québec, QC G1W 0C5, Canada",
      "phone_number": "(418) 800-7643",
      "location": {
        "lat": 46.7692218,
        "lng": -71.3036752
      },
      "waitings": 1
    },
    "user": {
      "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa",
      "name": "Yvon Lessoigné"
    },
    "timestamp": "2016-04-12T22:41:44.097Z",
    "ranking": 1
  }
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
  "deleted": {
    "id": "e9bd3e56-3745-481c-881f-68ba645c50ff",
    "clinic": {
      "id": "ChIJyxtkGGKWuEwRrfgllCcFA3I",
      "name": "Dermapure",
      "address": "#230, 1035 Avenue Wilfrid-Pelletier, Ville de Québec, QC G1W 0C5, Canada",
      "phone_number": "(418) 800-7643",
      "location": {
        "lat": 46.7692218,
        "lng": -71.3036752
      }
    },
    "user": {
      "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa",
      "name": "Yvon Lessoigné"
    },
    "timestamp": "2016-04-12T22:41:44.097Z"
  }
}
```