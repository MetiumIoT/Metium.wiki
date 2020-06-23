[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
## Podłączenie jednostki centralnej (rasbpery):
*  Do prądu - (w odpowiednio skonfigurowanym systemie powinien uruchomić się program irsmadar).
*  Do sieci: 
   - poprzez kabel Ethernet do sieci (umożliwia zobaczenie systemu oraz czujników),
   - poprzez wi-fi.
### Sprawdzenie systemu
#### 1. Ustalenie adresu IP w sieci 
Należy sprawdzić przydzielony numer IP urządzeniu. MAC adress podany jest w zestawie.

⇒ Jeśli są problem z ustaleniem adresu IP na routerze można sprawdzić aktualne IP komputera wpiętego w sieć i sprawdzić numery "w pobliżu".

#### 2.Program Metium w sieci lokalnej
Lokalnie (na komputerze w tej samej sieci) podając adres IP powinien się uruchomić panel logowania do systemu Metium.

#### 3. Logowanie
Login i hasło podane jest w zestawie.

### Sprawdzenie poprawności działania systemu
1. Po zalogowaniu do systemu powinny pojawić się wykresy z odczytami
   - dla czujników rejestrujących sygnał falowy - w opcji Monitor, 
   - dla czujników rejestrujących sygnał dyskretny - w opcji Connection.
2. Dla czujników dyskretnych zapisy powinny być również widoczne na zsynchronizowanej chmurze (jeśli funkcja [chmury](https://github.com/MetiumIoT/Metium/wiki/Pod%C5%82%C4%85czenie-systemu-pomiarowego-do-chmury---ustawienia-Proxy) jest dostępna). 

## Najczęstsze przyczyny braku połączenia
### Kanał radia
Czujniki i Jednostka Centralna muszą nadawać i odbierać na tym samym kanale.

W numerze naklejonym na sensor podany jest numer kanału (1, 2, 3) na który zaprogramowany jest czujnik. Standardowo dla sensorów ustawiany jest kanał nr 2.

W programie - kanał wybiera się w [konfiguracji](Konfiguracja). 



