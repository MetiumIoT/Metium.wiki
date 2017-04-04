
Zakładka Serwer pochodząca z programu IRS Madar.  W oknie znajduje się lista urządzeń, które są połączone z serwerem. Dane przechowywane w tabeli dotyczą parametrów związanych ze stanem połączenia. 

## Tabela
W tabeli znajdują się kolumny:

### Spot 
Nazwa nadana urządzeniu - w opcji **spot**, pole _nazwa_.
### Connection 
Informuje o statusie podłączenia urządzenia.
* server [1]
* slave [nr]
W nawiasie kwadratowym podawany jest numer urządzenia podłączanego w sieci.

### RSSI 
Zawiera informacje na temat zasięgu odbieranego przez serwer - siła sygnału, podawana w dBm.

### Last time 
Godzina ostatniego pomiaru.

### Call 
Ilość wysłanych wiadomości (ramek) od ostatniego uruchomienia czujnika.

### MAC 
Zawiera adres MAC urządzenia,

### VCC 
Dane na temat napięcia baterii w urządzeniu.

### Frame 
Zawiera adres bramki, przez którą łączy się urządzenie.

### Device 
Zawiera nazwę modelu urządzenia pomiarowego - ustawiane w opcji **spot** w polu _gatunek_.

## Okno opisu
Wybierając urządzenie z listy, wyświetlane są informacje w małym okienku. Znajdują się tu szczegółowe informacje o czujniku: 

* **Logon** - godzina ostatniego logowania, 
* **Reset** - godzina ostatniego przerwanego połączenia, 
* **Send RSSI** - siła sygnału wysyłania, **rec** - siła sygnału odbioru dBm
* **Messages** - ilość otrzymanych wiadomości z urządzenia (ramek) od ostatniego logowania; w nawiasie kwadratowym - ilość zgubionych ramek, 
* **VCC** - napięcie baterii w urządzeniu,
* **Mode** - interwał przesyłania danych, ustawiany w opcji **spot** w polu _interwał_,
* **Adress** - adres połączenia urządzenia z serwerem,
* **Version** - wersja oprogramowania urządzania.

