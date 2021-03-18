W systemie **Metium** możliwe jest ustawienie moniotoringu serwerów. W tym celu należy wykonać następujące czynności:

1. Uruchomić program w standardowym trybie bez dodatkowych parametrów, czyli **irsmadar.exe**
2. W opcji **Administracja-Konfiguracja-radio** wybrać wariant **watchdog HTTP**
3. W Sensor należy dopisać czujnik z uzupełnieniem pól:
   * **nazwa** - nadać nazwę dla czujnika
   * **miejsce** - wpisać adres serwera, który będzie monitorowany w schemacie **https://X/favicon.ico**, gdzie X to adres serwera np.**https://madar.com.pl/favicon.ico**
   * **MAC** - MAC adres w formacie **004B000X**, gdzie X jest kolejnym numerem nadawanym przez użytkownika np. **004B0001**
   * **gatunek** - **watchdog 1**


W przypadku braku pliku program pyta o `index.html`, a domyślny port to `443` i irsmadar należy uruchomić z opcją `-ssl` .