[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

W celu zapisu danych pomiarowych w chmurze należy skonfigurować połączenie, aby umożliwić komunikację pomiędzy systemem IRS, a serwerem. Przed podjęciem konfiguracji należy zebrać dane dotyczące chmury oraz urządzeń (hostów), z którymi ma odbywać się połączenie. W tym celu niezbędny jest:
* adres URL chmury oraz hosta 
* nazwa użytkownika (login) hosta, 
* hasło (wygenerowane automatycznie) token_password.

Aby przejść do konfiguracji należy przejść do opcji **Akcja -> Administration -> Konfiguracja**


### CHMURA


W oknie wywołanym przez opcję **Akcja->profil** należy skopiować:

* **token-password** 

W opcji **Administracja -> Operatorzy** należy wybrać użytkownika, następnie przejść do opcji **Uprawnienia** i zaznaczyć **[v]** :

* **zdalny dostęp**
* **remote request**

### HOST

W oknie konfiguracyjnym należy wypełnić pola:

* **host num** - numer host urządzenia,
* **URL** - adres chmury, do której mają zostać przekazywane dane pomiarowe zebrane przez system,
* **Login** - login użytkownika,
* **token-password** - hasło, które zostało wygenerowane w programie zainstalowanym na chmurze (należy wkleić skopiowaną wcześniej wartość).

### Problemy z synchronizacją
Gdy konfiguracja została przeprowadzona w sposób przedstawiony powyżej jednak synchronizacją nie powiodła się należy sprawdzić komunikaty w konsoli urządzenia, które ma nawiązać połączenie z chmurą. W przypadku wyświetlenia komunikatu:
* **HTTPSend internal connection error** jest to informacja o brakujących plikach w programie libeay32.dll oraz ssleay32.dll