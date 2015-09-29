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
"name": string,
"description": string,
"code": string,
"username": string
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
### Edycja istniejącego skryptu
POST `/auth/api/users/:username/scripts/update/:scriptName`
+ autoryzacja tokenem

```json
body: {

   "name": "nazwa",

   "description": "opis",

   "code": "kod skryptu"

}


Pola:
"name": string,
"description": string,
"code": string,
"username": string,
"scriptName": string
```
*****************************************************************************************
### Pobieranie informacji o pojedynczym skrypcie
GET `/auth/api/users/:username/scripts/:scriptName`
+ autoryzacja tokenem

```json
Pola:
"username": string
"scriptName": string
```
*****************************************************************************************