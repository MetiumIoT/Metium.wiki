[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
Odczyty z czujników zapisywane są w jednostce centralnej - jest możliwość przesyłania tych danych z jednostki centralnej (wielu jednostek centralnych) na konto w chmurze.
Aby możliwy był zapis danych pomiarowych w chmurze należy skonfigurować połączenie czyli umożliwić komunikację pomiędzy systemem Metium, a serwerem. 
Należy wykonać konfigurację chmury oraz hosta (jednostki centralnej).

### CHMURA
Należy utworzyć operatora, który będzie symulował dane urządzenie (jednostkę centalną).
W tym celu w opcji **Administracja -> Operatorzy** należy utworzyć użytkownika, następnie zaznaczyć go na liście i kliknąć klawisz **Uprawnienia** i zaznaczyć **[v]** 
* **zdalny dostęp**
* **remote request**
* Jednocześnie należy skopiować zawartość pola **token-password**, która będzie wymagana do ustawienia konfiguracji HOSTA

### HOST
Konfigurację hosta należy przeprowadzić w opcji **Akcja -> Administration -> Konfiguracja**
Na wyświetlonym ekranie wypełnić pola:

* **host num** - numer host urządzenia (wybrany przez użytkownika),
* **URL** - adres chmury, do której mają zostać przekazywane dane pomiarowe zebrane przez system,
* **Login** - login utworzonego użytkownika,
* **token-password** - hasło, które zostało wygenerowane w programie zainstalowanym na chmurze (należy wkleić skopiowaną wcześniej wartość).

### Problemy z synchronizacją
Gdy konfiguracja została przeprowadzona w sposób przedstawiony powyżej jednak synchronizacją nie powiodła się należy sprawdzić komunikaty w konsoli urządzenia, które ma nawiązać połączenie z chmurą. W przypadku wyświetlenia komunikatu:
* **HTTPSend internal connection error** jest to informacja o brakujących plikach w programie libeay32.dll oraz ssleay32.dll