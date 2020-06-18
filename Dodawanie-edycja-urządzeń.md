[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
Uzupełnianie pól przy dopisywaniu/edycji
### Dane
* Nazwa - nazwa urządzenia
* Stanowisko - stanowisko pomiarów
* Miejsce - miejsce, w którym znajduje się  urządzenie (ułatwia to lokalizacje w razie potrzeby)
* MAC - adres MAC urządzenia - jest niezbędny, ponieważ określa urządzenie, którego dotyczą ustawienia
* Gatunek - w tym polu wybiera się rodzaj urządzenia - określenie rodzaju urządzenia ma wpływ na elementy programu tj. diagramy oraz sposób wyświetlanych danych w module Dasboard i Database
* Interwał - odstęp wysyłanych danych do bazy - można ustawić na 9s, 1min, 5min, 15 min, 1h - nie wybierając opcji, domyślnie przypisany interwał to 3s
* transmiter - on/off
* Rodzaj - aktywny/alarmowy/zablokowany 
* Data - data, która opisuje dołączenie urządzenia 
* Icon - wybierany jest obraz identyfikujący rodzaj urządzenia/stanowiska
* Address

### Value3

* Chart - rodzaj wykresu
* Minimum - wartość minimalna 
* Optimum low - optymalna wartość minimalna
* Optimum high - optymalna wartość maksymalna
* Maximum - wartość maksymalna
* [Factor](https://github.com/MetiumIoT/Metium/wiki/Factor) - Faktor jest parametrem przez który przeliczane są surowe dane o liniowy współczynnik w celu uzyskania pomiarów w danej jednostce

Ustawienie tych wartości ma wpływ na zakres wykresów w **[Connection](https://github.com/MetiumIoT/Metium/wiki/Connection)** oraz diagramów w **[Dashboard](https://github.com/MetiumIoT/Metium/wiki/Dashboard)**.
