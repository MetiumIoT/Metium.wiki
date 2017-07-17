[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

Zakładka Serwer zawiera listę urządzeń, które są połączone z serwerem. Dane przechowywane w tabeli dotyczą parametrów związanych ze stanem połączenia. 

## Tabela
W tabeli znajdują się kolumny:

* **Spot** - nazwa nadana urządzeniu - w opcji **spot**, pole _nazwa_.
* **Connection** - informuje o statusie podłączenia urządzenia: 
  * server [1] 
  * slave [nr]
  * remote [remote_id : nr] - [CHMURA](Pod%C5%82%C4%85czenie-systemu-pomiarowego-do-chmury---ustawienia-Proxy): połączone sensory z jednostki centralnej 
W nawiasie kwadratowym podawany jest numer urządzenia podłączanego w sieci.

* **RSSI** - zawiera informacje na temat zasięgu odbieranego przez serwer - siła sygnału, podawana w dBm.
* **Last time** - godzina ostatniego pomiaru.
* **Call** - ilość wysłanych wiadomości (ramek) od ostatniego uruchomienia czujnika.
* **MAC** - zawiera adres MAC urządzenia,
* **VCC** - dane na temat napięcia baterii w urządzeniu.
* **Frame** - zawiera adres bramki, przez którą łączy się urządzenie.
* **Device** - zawiera nazwę modelu urządzenia pomiarowego - ustawiane w opcji **spot** w polu _gatunek_.

## Okno opisu 
Wybierając urządzenie z listy, wyświetlane są informacje w małym okienku. Znajdują się tu szczegółowe informacje o czujniku: 

* **Logon [ ]** - godzina ostatniego logowania - w nawiasach obok: [ilość wylogowań], 
* **Reset [ ]** - godzina ostatniego przerwanego połączenia - w nawiasach obok: [ilość przerwań], 
* **Send RSSI** - siła sygnału wysyłania, **rec** - siła sygnału odbioru dBm,
* **Messages [ ]** - ilość otrzymanych wiadomości z urządzenia (ramek) od ostatniego logowania; - w nawiasach obok: [ilość zgubionych ramek], 
* **VCC** - napięcie baterii w urządzeniu,
* **Mode** - interwał przesyłania danych, ustawiany w opcji **spot** w polu _interwał_,
* **Adress** - adres połączenia urządzenia z serwerem,
* **Version** - wersja oprogramowania urządzania.

