### Dodawanie wyników gry
POST `/auth/api/users/:username/game/scores`
+ autoryzacja tokenem

```json
body = {
   "score": 10101,
   "gameTime": 3456
}


```
*****************************************************************************************