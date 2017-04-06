Database jest modułem, który zawiera wszystkie zapisy danych przesyłanych przez urządzenia. 

### Pola w bazie

Numery urządzeń nadających / odbierających
* sourceID - źródłowy (z urządzenia)
* DestinationID - docelowy (do jakiego urządzenia)
* senderID - wysyłający (urządzenie które wysłało; ważne przy używaniu transmiterów)
* ReceiverID - odbierający (urządzenie które odebrało; ważne przy używaniu transmiterów)

### Wydruki i zestawienia
Module tym jest możliwość wygenerowania wydruku zestawienia okresowego, błędów i serwisowego. Aby przejść do podglądu wybranego zestawienia należy wybrać opcję zestawienia i wybrać okresowy, błędów lub serwisowy. 

Generowanie wykresu z tej części programu należy wybrać wykres -> dane. 

W opcji setup możliwe jest skonfigurowanie urządzenia.

### Wyświetlenie zapisów dotyczących określonych urządzeń

W module database istnieje możliwość wyodrębnienia zapisów znajdujących się w bazie danych dotyczących wyłącznie określonego czujnika poprzez wybranie go w filtrze znajdującym się na listą zapisów bazy.

### Wyświetlanie zapisów serwisowych

W module Database istnieje możliwość wyświetlenia tylko zapisów serwisowych ( hello, knock ) poprzez wybranie w filtrze opcji **sterowanie** ( opcja znajduje się w dolnej części okna poniżej listy zapisów w bazie ).