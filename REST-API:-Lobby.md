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
"username": string,
"password": string/null (opcjonalne)
```
*****************************************************************************************
### Opuszczanie lobby
POST `/auth/api/users/:username/lobby/leave/:lobby`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string
```
*****************************************************************************************
### Usuwanie lobby
DELETE `/auth/api/users/:username/lobby/delete/:lobby`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string
```
*****************************************************************************************
### Startowanie lobby
POST `/auth/api/users/:username/lobby/start/:lobby`
+ autoryzacja tokenem (może tylko master danego lobby)

```json
Pola:
"lobby": string,
"username": string
```
*****************************************************************************************
### Stopowanie lobby
POST `/auth/api/users/:username/lobby/stop/:lobby`
+ autoryzacja tokenem (może tylko master danego lobby)

```json
Pola:
"lobby": string,
"username": string
```
*****************************************************************************************
### Zmiana statusu gracza w lobby
POST `/auth/api/users/:username/lobby/:lobby/status`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string
```
*****************************************************************************************
### Pobieranie lobby do którego zapisany jest user
GET `/auth/api/users/:username/lobby/active`
+ autoryzacja tokenem

```json
Pola:
"username": string
```
*****************************************************************************************