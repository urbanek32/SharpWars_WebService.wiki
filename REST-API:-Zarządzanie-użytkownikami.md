### Dodawanie użytkowników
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


Przykładowy response:
{
  "status": 201,
  "group": "Users",
  "ID": "Created"
}
```
*****************************************************************************************

### Potwierdzenie adresu email (aktywacja konta)
GET `/api/users/{username}/activate/{token}`

*****************************************************************************************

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

Przykładowy response:
{
  "token": "eyJ0eXA....gqUrxTJXWDU1-U"
}
```
*****************************************************************************************

### Link do resetowania hasła
POST `/api/users/forgot_password`

```json
body: {

   "email": "email_usera"

}


Pola:
"email": string

Przykładowy response:
{
  "status": 200,
  "group": "Users",
  "ID": "ResetPasswordTokenSent"
}
```
*****************************************************************************************

### Resetowanie hasła
POST `/api/users/reset_password/{username}/{token}`

```json
body: {

   "newpassword": "nowe_haslo"

}


Pola:
"newpassword": string,
"username": string,
"token": string
```
*****************************************************************************************

### Zmiana hasła z wykorzystaniem starego hasła
POST `/auth/api/users/change_password`
+ autoryzacja tokenem
```json
body: {

   "email": "email",

   "newPassword": "nowe_haslo",

   "oldPassword": "stare_haslo"

}


Pola:
"newPassword": string,
"email": string,
"oldPassword": string

Przykładowy response:
{
   "status":200,
   "group":"Users",
   "ID":"PasswordChanged"
}
```
*****************************************************************************************
### Pobieranie informacji o użytkowniku
GET `/auth/api/users/:username/profile`
 + autoryzacja tokenem

```json
Pola:
"username": string

Przykładowy response:
{
   "created":1441741983798,
   "email":"jo.and@haha.com",
   "hobby":"",
   "location":"Place",
   "name":"Andre",
   "surname":"Bleeeee",
   "username":"endriusowy"
}
```
*****************************************************************************************
### Aktualizacja informacji o użytkowniku
PUT `/auth/api/users/:username/profile`
 + autoryzacja tokenem

```json
body: {

  "location": "miejscowość",
  "email": "adres email",
  "hobby": "hobby"

}


Pola:
"location": string,
"email": string,
"hobby": string

Przykładowy response:
{
   "status":204,
   "group":"Users",
   "ID":"Updated"
}
```
*****************************************************************************************