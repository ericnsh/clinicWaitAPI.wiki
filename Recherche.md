#### <code>GET</code> /search/clinics

Permet de rechercher dans la base de données des cliniques de google.

###### Entrée (_query parameter_)

>Token d'authentification nécessaire

**Paramètres obligatoires**

`latitude`  la latitude de la position à partir de laquelle on cherche une clinique.   
`longitude` la longitude de la position à partir de laquelle on cherche une clinique.

Exemple d'URL `/search/clinics?latitude=46.7752097&longitude=-71.30325359999999`.

**Paramètres facultatifs**

`radius` donne la distance en mètre à couvrir pour la recherche (Valeur par défaut de 3000)
Exemple pour trouver des clinique à moins de 500m l'URL sera:   
`/search/clinics?latitude=46.7752097&longitude=-71.30325359999999&radius=500`.

>La requête doit être URL encodée [(Comment URL encoder en JavaScript)](http://stackoverflow.com/questions/332872/how-to-encode-a-url-in-javascript)

###### Sortie
```JSON
{
    "clinics": [
        {
            "id": "ChIJqzGsQjuRuEwRaDqGFTslk_0",
            "name": "Clinique Santé Voyage à Québec",
            "vicinity": "3165 Chemin Saint-Louis, Ville de Québec",
            "distance": "2.2 km",
            "location": {
                  "lat": 46.7562665,
                  "lng": -71.29487639999999
             }
        }, 
        {...
    }]
}
```

#### <code>GET</code> /search/users

Permet de rechercher dans la base de données des cliniques de google.

###### Entrée (_query parameter_)

>Token d'authentification nécessaire

**Paramètres obligatoires**

`email`  l'adresse email de l'utilisateur recherché.   

Exemple d'URL `/search/users?email=yvonlessoigne@foo.com`.

**Aucun Paramètre**

>La requête doit être URL encodée [(Comment URL encoder en JavaScript)](http://stackoverflow.com/questions/332872/how-to-encode-a-url-in-javascript)

###### Sortie
```JSON
{
    "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa",
    "name": "Yvon Lessoigné",
    "email": "yvonlessoigne@foo.com",   
    "health_insurance_number" : "LESY12345678"  
}
```