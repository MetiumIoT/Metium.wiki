[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

Storage jest modułem, który zawiera wszystkie zapisy danych przesyłanych przez urządzenia. 

### Pola z danymi zapisywane w bazie
Odczyty sensorów:
* _**v1**_ - Vcc
* _**v2**_ - RSSI
* _**v3 .. v5**_ - dane pomiarowe 


Dane o urządzeniu
* **SEQ** - numer ramki (numerowane od 1 ... 256)
* **MAC** - numer Mac address

Dane o transmisji
* **ACTION** - wartość: 9 - przesył bezpośredni 

Numery urządzeń nadających / odbierających - numery są zapisane w **spot** w polu _address_
* _**sourceID**_ - źródłowy (z urządzenia)
* _**DestinationID**_ - docelowy (do jakiego urządzenia)
* _**senderID**_ - wysyłający (urządzenie które wysłało; ważne przy używaniu transmiterów)
* _**ReceiverID**_ - odbierający (urządzenie które odebrało; ważne przy używaniu transmiterów)

### Rekordy w Storage dla geofonu (MREC)

W storage geofonu (dostępne w opcji uruchomienia programu irsmadar z parametrem -recorder lub -norecorder )pod edycją pozycji powinny być wypełnione pola **sensor** oraz **gatunek** wartościami. W przypadku braku taki zapis należy uzupełnić w pierwszej pozycji dnia i posłużyć się opcją w **Storage operacje-repair data** , gdzie zostaną uzupełnione wartościami pola **sensor** i **gatunek** . Następne dane zapisywane po naprawie danych będą zawierały te wartości według schematu wcześniejszych danych.


Generowanie wykresu z tej części programu należy wybrać **wykres -> dane**. 

W opcji setup możliwe jest skonfigurowanie urządzenia.


### Wyświetlanie wyselekcjonowanych zapisów

W module Storage istnieje możliwość wyświetlenia tylko wyselekcjonowanych zapisów poprzez wybranie w filtrze (filtr znajduje się w dolnej części okna poniżej listy zapisów w bazie ) opcji:
1. **line1**- dane tylko z jednej linii geofonu
1. **line2**- dane tylko z drugiej linii geofonu
1. **line3** - dane tylko z trzeciej linii geofonu
1. **training** - dane oznaczone jako training
1. **fir50** - dane nie zawierające przydźwięku wynikającego z zasilania AC (50Hz)
1. **control** - dane serwisowe (knock, status, hello) informujące o stanie urządzenia.

### Repair data
Narzędzie repair data dostępne dla danych **MREC** oraz **MEAS** w **storage** dostępne pod opcją **operacje**.
Zadaniem tego narzędzia jest wprowadzenie zmian/naprawa danych.
Repair data należy użyć w przypadku:
* wprowadzenia zmian w jednym rekordzie w **edycji** np. uzupełnienie pól gatunek i sensor
* w **edycji** sensora, gdzie wprowadzone zostały zmiany np. w **account** w zakładce **alarmy**