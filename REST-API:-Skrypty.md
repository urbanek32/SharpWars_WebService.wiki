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

Przykładowy response:
{
   "status":201,
   "group":"Scripts",
   "ID":"Created"
}
```
*****************************************************************************************

### Pobieranie spersonalizowanej listy skryptów
GET `/auth/api/users/:username/scripts/list`
+ autoryzacja tokenem

```json
Pola:
"username": string

Przykładowy response:
[  
   {  
      "name":"PanzerVor",
      "description":"Ale Beliar nie znosił widoku światła i niszczył wszystko, co Innos stworzył. Ujrzał wtedy Adanos, że w ten sposób nic nie może istnieć na świecie - ani jasność, ani mrok. Stanął więc między swymi braćmi i próbował pojednać ich między sobą… jednakże bez skutku.",
      "code":"v = Vector3(0, 0, -10)\nwhile v.x > -100 do\n    PanzerVor(v)\n    v.x = v.x - 10\nend",
      "_id":"55f851c9765ad21354aeccce"
   },
   {  
      "name":"nowy",
      "description":"jak",
      "code":"co",
      "_id":"560ad230d17ad4180c8be5d0"
   }
]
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

Przykładowy response:
{
   "status":204,
   "group":"Scripts",
   "ID":"Updated"
}
```
*****************************************************************************************
### Pobieranie informacji o pojedynczym skrypcie
GET `/auth/api/users/:username/scripts/:scriptName`
+ autoryzacja tokenem

```json
Pola:
"username": string
"scriptName": string

Przykładowy response:
{  
   "name":"PanzerVor",
   "description":"Ale Beliar nie znosił widoku światła i niszczył wszystko, co Innos stworzył. Ujrzał wtedy Adanos, że w ten sposób nic nie może istnieć na świecie - ani jasność, ani mrok. Stanął więc między swymi braćmi i próbował pojednać ich między sobą… jednakże bez skutku.",
   "code":"v = Vector3(0, 0, -10)\nwhile v.x > -100 do\n    PanzerVor(v)\n    v.x = v.x - 10\nend",
   "_id":"55f851c9765ad21354aeccce"
}
```
*****************************************************************************************