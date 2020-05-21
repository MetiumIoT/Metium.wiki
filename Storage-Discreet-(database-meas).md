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


### Repair data
Narzędzie repair dostępne pod opcją **operacje**.
Zadaniem tego narzędzia jest wprowadzenie zmian/naprawa danych.
Repair data należy użyć w przypadku:
* wprowadzenia zmian w jednym rekordzie w **edycji** np. uzupełnienie pól gatunek i sensor
* w **edycji** sensora, gdzie wprowadzone zostały zmiany np. w **account** w zakładce **alarmy**