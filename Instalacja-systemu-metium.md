[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
# Podłączenie Jednostki Centralnej (rasbperry)
## Do prądu
Po podłączeniu Jednostki Centralnej powinien uruchomić się program irsmadar, tak skonfigurowany by czujniki były widoczne w systemie.

## Poprzez kabel Ethernet do sieci.
### 1. Ustalenie adresu IP w sieci 
Należy sprawdzić przydzielony numer IP urządzeniu. MAC adress podany jest w zestawie.

⇒ Jeśli są problem z ustaleniem adresu IP na routerze można sprawdzić aktualne IP komputera wpiętego w sieć i sprawdzić numery "w pobliżu".

### 2. Uruchomienie lokalne programu w przeglądarce
Lokalnie (na komputerze w tej samej sieci) podając adres IP.

### 3. Logowanie
Login i hasło podane jest w zestawie.

## Sprawdzenie poprawności działania systemu
1. Po zalogowaniu do systemu w opcji [Serwer](server) powinny być widoczne wszystkie sensory.
2. Zapisy powinny być również widoczne na zsynchronizowanej chmurze. 
Zobacz: [Podłączenie systemu pomiarowego do chmury ustawienia Proxy](https://github.com/MetiumIoT/Metium/wiki/Pod%C5%82%C4%85czenie-systemu-pomiarowego-do-chmury---ustawienia-Proxy)

Adres i hasła podane są w zestawie.


## Najczęstsze przyczyny braku połączenia
### Kanał radia
Czujniki i Jednostka Centralna muszą nadawać i odbierać na tym samym kanale.

W numerze naklejonym na sensor podany jest numer kanału (1, 2, 3) na który zaprogramowany jest czujnik. Standardowo dla sensorów ustawiany jest kanał nr 2.

W programie - kanał wybiera się w [konfiguracji](Konfiguracja). 



