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