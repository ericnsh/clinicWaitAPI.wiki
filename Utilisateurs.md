#### <code>GET</code> /users/:id

Permet d'afficher l'utilisateur à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètre**


###### Sortie
Retourne l'utilisateur
```JSON
{
    "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa",
    "name": "Yvon Lessoigné",
    "email": "yvonlessoigne@foo.com",   
    "health_insurance_number" : "LESY12345678"  
}
```