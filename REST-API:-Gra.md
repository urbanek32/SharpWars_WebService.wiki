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
   "status":201,
   "group":"Game",
   "ID":"PlayerFinished"
}
```
*****************************************************************************************