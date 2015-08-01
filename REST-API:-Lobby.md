### Dodawanie użytkowników
POST `/auth/api/users/:username/lobby/add`

```json
body: {

   "countOfMembers": "ilość graczy",

   "name": "nazwa",

   "encrypted": "true/false",

   "password": "hasło / null"

}


Pola:
"countOfMembers": integer,
"name": string,
"encrypted": boolean,
"surname": string,
"password": string/null
```
*****************************************************************************************
