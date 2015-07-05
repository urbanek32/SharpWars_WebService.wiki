# Jira - co i jak?

Tworząc nowego taska należy wybrać jego typ:

1. BUG - samo się tłumaczy. Najlepiej umieścić screena lub szczegółoweo opisać co zrobić, aby zreprodukować bug'a.

2. STORY - ogólne stwierdzenie, use case, który chcemy zrobić.

3. TASK - zadanie, jasno zdefiniowane zadanie do wykonania, techniczne.

4. EPIC - bardzo szerokie pojęcie, np "Interfejs użytkownika". Raczej nie będziemy tego tworzyć w dużych ilościach.


Jeśli zainteresujesz się jakimś zadaniem, należy przypisać je na siebie. Rozpoczynając pracę należy kliknąć "In Progress", co powoli jasno zasygnalizować, ze dane zadanie jest już przez kogoś realizowane. Po ukończeniu zadania należy wystawić "Pull request'a" na GitHubie i poprosić kogoś o zrobienie review. W tym czasie task powinien mieć stan "Resolved". Po pozytywnym review task kod powinien zostać zmergowany do mastera. Task otrzyma status "Closed", kiedy będziemy ogarniać sprinty (październik).

# GitHub
Każdy task na JIRA posiada swój identyfikator. W GitHubie należy zawsze dla każdego zadania stworzyć nową gałąź o nazwie takiej, jak identyfikator taska. Gałąź zawierająca kod danego zadania powinna zostać usunięta po zmergowaniu do mastera. Należy pamiętać, aby zmiany zawierały się w jednym commicie, co pozwoli na łatwe mergowanie.
Commity powinny być oznaczone tekstem "PG-xx: commit message", gdzie xx to numer zadania.


# Ciekawe linki
1. AngularJS: http://www.codecademy.com/learn/learn-angularjs
2. MongoDb: http://docs.mongodb.org/manual/
3. NodeJs: http://expressjs.com/
4. BootstrapCSS: http://kursbootstrap.pl/category/css-2/
5. JavaScript: http://www.w3schools.com/js/
6. GitHub: https://git-scm.com/book/pl/v1/Pierwsze-kroki-Podstawy-Git