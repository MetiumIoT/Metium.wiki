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

### Wydruki i zestawienia
Moduł daje możliwość wygenerowania wydruku zestawienia okresowego, błędów i serwisowego. Aby przejść do podglądu wybranego zestawienia należy wybrać opcję zestawienia i wybrać okresowy, błędów lub serwisowy. 

* **kartoteka**: pozwala na wyświetlenie zestawienia z przeliczeniem wartości na: amplitude, RMS, energię FFT, wartość pierwszej i drugiej częstotliwości, training i kurtozę. Wcześniej należy zdefiniować za jaki okres i czujnik ma zostać wygenerowane zestawienie.

wydruk danych: zaznaczyć SEQ, program podaje zgubione LOST. Ostani numer lp. określa liczbę message

**Format:**
 1. **[pusty]** - generowane jest standardowe zestawienie wyświetlane w programie z możliwością zapisu w formacie PDF
 1. **csv** - generowane jest zestawienie w formacie csv (umożliwia wykonanie eksportu na zewnątrz z programu Metium)
 1. **audio** - generowane jest zestawienie audio

* **serwisowy**:  podsumowanie liczby ramek, + filtrowanie rodzaju

Generowanie wykresu z tej części programu należy wybrać **wykres -> dane**. 

W opcji setup możliwe jest skonfigurowanie urządzenia.

### Wyświetlenie zapisów dotyczących określonych urządzeń

W module Storage istnieje możliwość wyodrębnienia zapisów znajdujących się w bazie danych dotyczących wyłącznie określonego czujnika poprzez wybranie go w filtrze znajdującym się na listą zapisów bazy.

### Wyświetlanie zapisów serwisowych

W module Storage istnieje możliwość wyświetlenia tylko zapisów serwisowych ( hello, knock ) poprzez wybranie w filtrze opcji **sterowanie** ( opcja znajduje się w dolnej części okna poniżej listy zapisów w bazie ).

### Repair data
Narzędzie repair data dostępne dla danych **MREC** oraz **MEAS** w **storage** dostępne pod opcją **operacje**.
Zadaniem tego narzędzia jest wprowadzenie zmian/naprawa danych.
Repair data należy użyć w przypadku:
* wprowadzenia zmian w jednym rekordzie w **edycji** np. uzupełnienie pól gatunek i sensor
* w **edycji** sensora, gdzie wprowadzone zostały zmiany np. w **account** w zakładce **alarmy**