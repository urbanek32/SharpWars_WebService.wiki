### Dodawanie użytkowników
POST `/auth/api/users/:username/lobby/add`
+ autoryzacja tokenem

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
"password": string/null
```
*****************************************************************************************
