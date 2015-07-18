### Dodawanie uzytkowników
POST `/api/users/add`

```json
body: {

   "username": "jakieś_username",

   "password": "jakiś_pass",

   "name": "imię",

   "surname": "nazwisko",

   "email": "email"

}


Pola:
"username": string,
"password": string,
"name": string,
"surname": string,
"email": string
```
*****************************************************************************************

### Potwierdzenie adresu email (aktywacja konta)
GET `/api/users/{username}/activate/{password_hash}`



### Logowanie do konta
POST `/api/users/login`

```json
body: {

   "username": "jakieś_username",

   "password": "jakiś_pass"

}


Pola:
"username": string,
"password": string
```
*****************************************************************************************