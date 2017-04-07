Aplikacja korzysta z PostgreSQL, którego trzeba sobie jakoś zainstalować. Na Windowsie domyślnie się sam potem uruchamia, na Linuxie mi przynajmniej nie i trzeba uzyć `sudo service postgresql start`. Trzeba też ręcznie założyć w nim bazę danych `dziekanat` oraz użytkownika `ubuntu`. Pod Windowsem można to zrobić przez pgAdmina
, który się instaluje z wersja EnterpriseDB PostgreSQLa, czyli pierwszą proponowaną gdy się próbuje ściągnąć na Windowsa to cudo. Gdzie indziej trzeba sobie jakoś radzić przez wiersz poleceń i psql:
```
psql
CREATE DATABASE "dziekanat";
createuser ubuntu
```

Po założeniu bazy danych w folderze aplikacji najlepiej uruchomić (w głównym folderze) `npm run recreate-tables`, co powinno założyć wszystkie tabele w bazie danych, klucze obce itd. Przy każdym uruchomieniu tego skrypciku wszystkie tabele są najpierw usuwane, a potem zakładane na nowo, więc można to uruchamiać zawsze jak się modele zmienią, ale dane przepadną.

Po uruchomieniu aplikacja będzie przestawała działać najpóźniej po obsłużeniu pierwszego requesta. Żeby poprawić sytuację w folderze głównym aplikacji trzeba dodać folder `logs` (gdzie trafiać będą logi, m.in. zapytania kierowane do serwera). Od tej pory aplikacja będzie działać do momentu próby odzyskania hasła.

Żeby wysyłanie maili zaczęło działać trzeba stworzyć kolejny folder i kolejny pliczek: `sekrety/sekrety.js`. W pliczku powinno znaleźć się:
```
exports.apiKey = '<klucz do API SendGrida>';
```
gdzie SendGrid to jakiś serwis rozsyłający maile, którego za darmo mam(y?) z GitHuba do końca studiów. Node samo z siebie niekoniecznie potrafi to robić, a podpięcie np. Gmaila to w ogóle przygoda i nie warto. Kluczyk musi być tajemnicą, więc wam go podeślę jakoś, i sobie go wkleicie, i będzie działać. Na miesiąc możemy wysłać tylko 15000 wiadomości, więc oszczędzajcie.