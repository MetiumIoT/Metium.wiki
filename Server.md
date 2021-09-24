[Discreet <<](https://github.com/MetiumIoT/Metium/wiki/Discreet-module/)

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
* **MAC** - zawiera adres MAC urządzenia, w przypadków sensorów STM, które są rejestrowane w bazie discreet w adresie MAC zapisane po informacji o typie czujnika znajduje się informacja o host num zapisanej w [Konfiguracji](https://github.com/MetiumIoT/Metium/wiki/Konfiguracja) Metium.
* **VCC** - dane na temat napięcia baterii w urządzeniu.
* **Frame** - zawiera adres bramki, przez którą łączy się urządzenie.
* **Device** - zawiera nazwę modelu urządzenia pomiarowego - ustawiane w opcji **spot** w polu _gatunek_.

## Okno opisu 
Wybierając urządzenie z listy, wyświetlane są informacje w małym okienku. Znajdują się tu szczegółowe informacje o czujniku: 

* **hello** - czas ostatniego komunikatu HELLO i liczba ogołem (synchronizacja )
* **reset** - jw, jak zgubi syngronizację to wysyła
* **send RSSI** - siła sygnału odebranego przez sensor z RPI i odwrotnie
* **messages** - liczba odebranych( pominiętych/uszkodzonych)
* **VCC** - napięcie baterii w urządzeniu,
* **Mode** - interwał przesyłania danych, ustawiany w opcji **spot** w polu _interwał_,
* **Adress** - adres połączenia urządzenia z serwerem,
* **Version** - wersja oprogramowania urządzania.
