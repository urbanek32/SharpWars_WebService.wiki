### Dodawanie nowego lobby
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

### Pobieranie listy lobby
GET `/auth/api/users/:username/lobby/list`
+ autoryzacja tokenem

```json
Pola:
"username": string
```
*****************************************************************************************
### Dołączanie do lobby
POST `/auth/api/users/:username/lobby/join/:lobby`
+ autoryzacja tokenem

```json
body: {

   "password": "hasło / null"

}


Pola:
"lobby": string,
"password": string/null (opcjonalne)
```
*****************************************************************************************