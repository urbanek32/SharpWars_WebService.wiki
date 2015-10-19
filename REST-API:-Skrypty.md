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
      "_id":"562509d24b26134d0fe5d49b",
      "code":"a: {a:5, b:6}",
      "codeRevisions":[  
         {  
            "dateTime":1445267922118,
            "codeLength":8,
            "code":"a: {a:5}"
         },
         {  
            "dateTime":1445268108293,
            "codeLength":13,
            "code":"a: {a:5, b:6}"
         }
      ],
      "description":"testowy",
      "name":"pierwszy"
   },
   {  
      "name":"drugi",
      "description":"No bo tak",
      "code":"haha = 0",
      "codeRevisions":[  
         {  
            "dateTime":1445268279549,
            "codeLength":8,
            "code":"haha = 0"
         }
      ],
      "_id":"56250b37c61871b20f8fabf2"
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
   "_id":"562509d24b26134d0fe5d49b",
   "code":"a: {a:5, b:6}",
   "codeRevisions":[  
      {  
         "dateTime":1445267922118,
         "codeLength":8,
         "code":"a: {a:5}"
      },
      {  
         "dateTime":1445268108293,
         "codeLength":13,
         "code":"a: {a:5, b:6}"
      }
   ],
   "description":"testowy",
   "name":"pierwszy"
}
```
*****************************************************************************************