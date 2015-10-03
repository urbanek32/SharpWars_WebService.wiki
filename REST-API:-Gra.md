### Dodawanie wyników gry
POST `/auth/api/users/:username/game/scores`
+ autoryzacja tokenem

```json
body = {
   "score": "wynik z ostatniej gry",
   "gameTime": "czas ostatniej gry dla danego gracza w sekundach"
}

Pola:
"score": integer,
"gameTime": integer

Przykładowy response:
{
  "status": 201,
  "group": "Scores",
  "ID": "Added"
}
```
*****************************************************************************************
### Pobieranie wyników gry dla danego gracza
GET `/auth/api/users/:username/game/scores`
+ autoryzacja tokenem

```json
Pola:
username: string

Przykładowy response:
{
  "lastGameScore": 170,
  "lastGameTime": 23,
  "summaryGameScore": 350,
  "summaryGameTime": 48,
  "username": "endrius"
}
```
*****************************************************************************************
### Pobieranie topowych wyników
GET `/auth/api/users/:username/game/topscores/:criteria/:sorting/:limit`
+ autoryzacja tokenem

```json
Pola:
criteria: string, dozwolone wartości: "lastGameScore", "lastGameTime", "summaryGameScore", "summaryGameTime";
sorting: string, dozwolone wartosci: asc/desc
limit: number, liczba ograniczajaca ilość wyników

Przykładowy response:
[
  {
    "_id": "560fa0f62184fe09cd518afc",
    "lastGameScore": 100,
    "lastGameTime": 789,
    "summaryGameScore": 567,
    "summaryGameTime": 3456,
    "username": "testowy_01"
  },
  {
    "_id": "560f9741ee3f25c4b809a156",
    "lastGameScore": 170,
    "lastGameTime": 23,
    "summaryGameScore": 350,
    "summaryGameTime": 48,
    "username": "endrius"
  },
  {
    "_id": "560fa10f2184fe09cd518afd",
    "lastGameScore": 2100,
    "lastGameTime": 3789,
    "summaryGameScore": 2567,
    "summaryGameTime": 13456,
    "username": "testowy_02"
  }
]
```
*****************************************************************************************