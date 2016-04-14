##### <code>POST</code> /signup

Cet appel permet l'ajout d'un nouvel utilisateur unique dans la base de données.

###### Entrée (_body_)

```
name: String
health_insurance_number : String
email: String
password: String
```

###### Sortie
```JSON
{
    "email": "yvonlessoigne@foo.com",
    "name": "Yvon Lessoigné",
    "health_insurance_number" : "LESY12345678",
    "id": "383ccc20-00e8-11e6-b5b7-0dbb07037bfa"
}
```

L'`id` est l'identifiant unique de l'utilisateur.