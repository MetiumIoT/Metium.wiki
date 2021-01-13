[Discreet <<](https://github.com/MetiumIoT/Metium/wiki/Discreet-module/)

W tym module istnieje możliwość wygenerowania wykresów wartości mierzonych lub zasilania wybranego urządzenia.
W Chart istnieje możliwość wygenerowania wykresów:
* VCC
* [Value](https://github.com/MetiumIoT/Metium/wiki/Chart-Value) 
* [Random](https://github.com/MetiumIoT/Metium/wiki/Chart-Random-(Discreet))
* [Spectrum](https://github.com/MetiumIoT/Metium/wiki/Spectrum-discreet)

W funkcji Chart jest możliwość wygenerownia zestawień w postaci tabeli:
* Interval - domyślne dane czujnika skonfigurowane w opcji Sensor
* Alarms - zarejestrowane alarmów
* Random - dane pomiarowe wskazanej wartości
* Working - ilość i czas wykonanej pracy
* State - status czujników dopisanych do bazy

### Poruszanie się po wykresie (dotyczy Value, VCC i Random)

Po wygenerowanym wykresie możliwe jest przemieszanie się poprzez przesuwanie za pomocą myszy (lewy przycisk) w lewo lub w prawo. Możliwe jest przybliżenie i oddalenie widoku wykresy za pomocą rolki myszy (scroll). Ponadto na samym wykresie znajdują się przyciski nawigacyjne, które są odpowiedzialne za:

* Up - przesunięcie wykresu do góry,
* Max - pomniejszenie wykresu/powiększenie skali w celu prezentacji wartości maksymalnych,
* Lock - zablokowanie zmiany skali - pozwala to na pozostawienie tej samej skali podczas poruszania się po wykresie,
* Min - powiększenie wykresu/pomniejszenie skali w celu prezentacji wartości minimalnych,
* Down - przesunięcie wykresu na dół.



# Inne sposoby uzyskania wykresów:

* Aby wygenerować wykres o określonych parametrach należy posłużyć się opcją **database -> wykres -> dane**

Należy wybrać:
1. zakres czasu from (od) till (do),
2. odstępy czasu (raster),
3. czujnik/czujniki,
4. wartości, na podstawie których ma zostać wygenerowany wykres ( V3 )* 

* Generowanie wykresu wybranego czujnika w module Sensor
Należy wybrać:

1. czujnik z listy,
2. opcję **Dashboard** znajdującą się nad listą czujników
3. w zależności od rodzaju informacji jakie interesują użytkownika należy wybrać opcję **data**, aby wyświetlić wykres z danymi rejestrowanymi przez czujnik lub **VCC** aby wyświetlić wykres obrazujący wartości napięcia zasilającego urządzenie

* Określanie zakresów wykresów/diagramów (dotyczy connection i chart)

**Sensor -> ( należy wybrać czujnik ) -> edycja -> value3 -> min max**

Po ustaleniu zakresu wykresy/diagramy będą wyświetlały dane w ustawionych przedziałach.

