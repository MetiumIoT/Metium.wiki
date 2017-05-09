[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

Database jest modułem, który zawiera wszystkie zapisy danych przesyłanych przez urządzenia. 

### Pola z danymi zapisywane w bazie
Odczyty sensorów:
* _v1_ - Vcc
* _v2_ - RSSI
* _v3 .. v5_ - dane pomiarowe 


Dane o urządzeniu
* SEQ - numer ramki (numerowane od 1 ... 256)
* MAC - numer Mac address

Dane o transmisji
* ACTION - wartość: 9 - przesył bezpośredni 

Numery urządzeń nadających / odbierających - numery są zapisane w **spot** w polu _address_
* _sourceID_ - źródłowy (z urządzenia)
* _DestinationID_ - docelowy (do jakiego urządzenia)
* _senderID_ - wysyłający (urządzenie które wysłało; ważne przy używaniu transmiterów)
* _ReceiverID_ - odbierający (urządzenie które odebrało; ważne przy używaniu transmiterów)

### Wydruki i zestawienia
Module tym jest możliwość wygenerowania wydruku zestawienia okresowego, błędów i serwisowego. Aby przejść do podglądu wybranego zestawienia należy wybrać opcję zestawienia i wybrać okresowy, błędów lub serwisowy. 

Generowanie wykresu z tej części programu należy wybrać wykres -> dane. 

W opcji setup możliwe jest skonfigurowanie urządzenia.

### Wyświetlenie zapisów dotyczących określonych urządzeń

W module database istnieje możliwość wyodrębnienia zapisów znajdujących się w bazie danych dotyczących wyłącznie określonego czujnika poprzez wybranie go w filtrze znajdującym się na listą zapisów bazy.

### Wyświetlanie zapisów serwisowych

W module Database istnieje możliwość wyświetlenia tylko zapisów serwisowych ( hello, knock ) poprzez wybranie w filtrze opcji **sterowanie** ( opcja znajduje się w dolnej części okna poniżej listy zapisów w bazie ).