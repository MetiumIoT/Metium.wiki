W systemie **Metium** możliwe jest ustawienie moniotoringu serwerów. W tym celu należy wykonać następujące czynności:

1. Uruchomić program w standardowym trybie bez dodatkowych parametrów, czyli **irsmadar.exe**
2. W opcji **Administracja-Konfiguracja-radio** wybrać wariant **watchdog HTTP** (w przypadku braku dopisanego sensora z gatunkiem watchdog nie należy uruchamiać radia watchdog HTTP, ponieważ może do spowodować awarię systemu)
3. W Sensor należy dopisać czujnik z uzupełnieniem pól:
   * **nazwa** - nadać nazwę dla czujnika
   * **miejsce** - wpisać adres serwera, który będzie monitorowany w schemacie **https://X/favicon.ico**, gdzie X to adres serwera np.**https://madar.com.pl/favicon.ico**
   * **MAC** - MAC adres w formacie **004B000X**, gdzie X jest kolejnym numerem nadawanym przez użytkownika np. **004B0001**
   * **gatunek** - **watchdog 1**
      - interpretacja pól w2 / w3 dla sensora watchdog: connected: numer błędu ramki http (200 oznacza OK) / time: czas trwania zapytania 

W przypadku braku pliku program pyta o `index.html`, a domyślny port to `443` i irsmadar należy uruchomić z opcją `-ssl` .

### Lighthouse

W Metium możliwe jest, aby program monitorowany sam zgłaszał się do wybranego programu tzw. latarnia morska. W tym celu należy przejść do opcji **Administracja-konfiguracja** w sekcji **lighthouse** należy uzupełnić pola:
* **URL** - adresem do Metium, do którego ma zostać wysyłana informacja na temat działania "czujnika"
* **MAC** - adresem MAC ustalonym samodzielnie przez użytkownika, adres ten będzie widoczny w module serwer w Metium, do którego bedzie wysyłana informacja o działaniu


### Sprawdzanie zużycia energii

W celu weryfikacji poboru energii przez serwer należy zalogować  na serwer i wykonać komendę: `upsc digituspro@nazwa_serwera`

Wyświetlone zostaną infomacji - informacja na temat zużycia będzie zawarta w linii o treści **ups.load: 18** - to jest obciążenie upsa w % , czyli 2700x0.18 dla W(atów), lub 3000x0.18 dla VA