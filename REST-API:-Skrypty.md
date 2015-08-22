### Dodawanie nowego skryptu
POST `/auth/api/users/:username/scripts/add`
+ autoryzacja tokenem

```json
body: {

   "name": "nazwa",

   "description": "opis",

   "code": "kod skryptu"

}


Pola:
"countOfMembers": integer,
"name": string,
"description": string,
"code": string
```
*****************************************************************************************

### Pobieranie spersonalizowanej listy skryptów
GET `/auth/api/users/:username/scripts/list`
+ autoryzacja tokenem

```json
Pola:
"username": string
```
*****************************************************************************************