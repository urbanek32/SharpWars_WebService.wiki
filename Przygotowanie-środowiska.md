# Środowisko
### Aby uruchomić projekt nodeJs wykonaj następujące kroki:

1. Zainstaluj system linux (kroki podane na przykładzie Ubuntu 14.04 64-bit).
2. Zainstaluj git'a: `sudo apt-get install git gitk git-gui`
4. Zainstaluj mongoDB: `sudo apt-get install mongodb`
5. Zainstaluj nodejs: 
     `sudo apt-get install curl`

     `curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -`

     `sudo apt-get install nodejs`

6. Zainstaluj npm: `sudo apt-get install npm`.
7. Wykonaj `node -v`. Jeśli polecenie nie zostanie rozpoznane to wykonaj punkt 8. Jesli nie to kontynuuj od 9.
8. Dodaj link symboliczny: `sudo ln -s /usr/bin/nodejs /usr/sbin/node`
9. Pobierz repozytorium do katalogu projektu: `git clone https://github.com/urbanek32/SharpWars_WebService.git`
10. Wejdź do katalogu, w którym znajduje się repozytorium, następnie uruchom `npm install`. Polecenie to zainstaluje zależności nodejs lokalnie w katalogu projektu.
11. Zainstaluj grunt: `sudo npm -g install grunt-cli`.
12. Zainstaluj bower: `sudo npm -g install bower`
13. Uruchom polecenie: `bower install`.
14. Uruchom polecenie: `npm install grunt@0.4.4`.
15. Zbuduj projekt poleceniem: `grunt`.
16. Jesli się nic nie wysypało to powinieneś być szczęśliwy, w przeciwnym wypadku walcz próbując naprawić.
17. Użyj `grunt serve`, aby widzieć wyniki swojej pracy w przeglądarce.
18. Użyj `grunt serve:dist`, aby sprawdzić jak wygląda wersja skompilowana projektu.
19. Zainstaluj Mongo-server: `sudo apt-get install mongodb-server`.
20. Zainstaluj konsolowego klienta mongo: `sudo apt-get install mongodb-clients`.
21. Uruchom usługę bazy danych: `mongod`.
22. Wykonaj polecenie `mongo`, jeśli nie ma błędów tzn. że baza działa. Wykonaj `exit`.

### IDE
Zarejestruj się na stronie https://www.jetbrains.com/webstorm/ używając adresu email w domenie PG. Uzyskaj dostęp do WebStorma (roczna).
