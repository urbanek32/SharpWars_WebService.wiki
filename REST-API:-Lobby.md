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

Przykładowy response:
{  
   "status":201,
   "group":"Lobby",
   "ID":"Created"
}
```
*****************************************************************************************
### Pobieranie listy lobby
GET `/auth/api/users/:username/lobby/list`
+ autoryzacja tokenem

```json
Pola:
"username": string

Przykładowy response:
[  
   {  
      "countOfMembers":2,
      "encrypted":true,
      "master":"test",
      "name":"A",
      "players":[  
         {  
            "username":"test",
            "state":"waiting",
            "remoteAddress":"::ffff:127.0.0.1"
         }
      ],
      "state":"waiting"
   },
   {  
      "countOfMembers":2,
      "encrypted":false,
      "master":"test_01",
      "name":"Gra_Test_01",
      "players":[  
         {  
            "username":"test_01",
            "state":"waiting",
            "remoteAddress":"::ffff:127.0.0.1"
         },
         {  
            "username":"endrius",
            "state":"waiting",
            "remoteAddress":"::ffff:127.0.0.1"
         }
      ],
      "state":"waiting"
   }
]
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

Przykładowy response:
{  
   "status":201,
   "group":"Lobby",
   "ID":"UserAdded"
}
```
*****************************************************************************************
### Opuszczanie lobby
POST `/auth/api/users/:username/lobby/leave/:lobby`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string

Przykładowy response:
{  
   "status":204,
   "group":"Lobby",
   "ID":"PlayerRemoved"
}
```
*****************************************************************************************
### Usuwanie lobby
DELETE `/auth/api/users/:username/lobby/delete/:lobby`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string

Przykładowy response:
{  
   "status":204,
   "group":"Lobby",
   "ID":"Deleted"
}
```
*****************************************************************************************
### Startowanie lobby
POST `/auth/api/users/:username/lobby/start/:lobby`
+ autoryzacja tokenem (może tylko master danego lobby)

```json
Pola:
"lobby": string,
"username": string

Przykładowy response:
{  
   "status":204,
   "group":"Lobby",
   "ID":"Started"
}
```
*****************************************************************************************
### Stopowanie lobby
POST `/auth/api/users/:username/lobby/stop/:lobby`
+ autoryzacja tokenem (może tylko master danego lobby)

```json
Pola:
"lobby": string,
"username": string

Przykładowy response:
{
  "status": 204,
  "group": "Lobby",
  "ID": "Stopped"
}
```
*****************************************************************************************
### Zmiana statusu gracza w lobby
POST `/auth/api/users/:username/lobby/:lobby/status`
+ autoryzacja tokenem

```json
Pola:
"lobby": string,
"username": string

Przykładowy response:
{  
   "status":204,
   "group":"Lobby",
   "ID":"PlayerUpdated"
}
```
*****************************************************************************************
### Pobieranie lobby do którego zapisany jest user
GET `/auth/api/users/:username/lobby/active`
+ autoryzacja tokenem

```json
Pola:
"username": string

Przykładowy response:
[  
   {  
      "countOfMembers":2,
      "encrypted":false,
      "master":"test_01",
      "name":"Gra_Test_01",
      "players":[  
         {  
            "username":"test_01",
            "state":"ready",
            "remoteAddress":"::ffff:127.0.0.1"
         },
         {  
            "username":"endrius",
            "state":"waiting",
            "remoteAddress":"::ffff:127.0.0.1"
         }
      ],
      "state":"waiting"
   }
]
```
*****************************************************************************************