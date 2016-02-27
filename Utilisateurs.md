#### <code>GET</code> /users/:id

Permet d'afficher l'utilisateur à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètre**


###### Sortie
Retourne l'utilisateur
```JSON
[
    {
        "email": "john.smith@mail.com",
        "name": "John Smith",
        "id": "53ec122d27aafe77d8c37b8"
    }
]
```