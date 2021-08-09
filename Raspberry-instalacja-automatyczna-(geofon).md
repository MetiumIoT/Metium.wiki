1. Należy połączyć się przez **WinSCP** z **dane.emadar.eu** (dane zapisane w zeszycie).
2. Po zalogowaniu przejść do katalogu **/opt/metsystem**.
3. Pobrać znajdujące się tam archiwum **premetium.img.7z** i rozpakować na komputerze.
4. Rozpakowany obraz nagrać na kartę microSD (utworzyć **boota**) przy użyciu programu np. **Win32DiskImager**
5. Przygotowaną kartę włożyć do RPI, następnie podłączyć Ethernet i zasilanie. W przypadku połączenia do Internetu za pomocą WiFi należy należy dokonać zmian konfiguracyjnych w plikach **dietpi-wifi.txt** i **dietpi.txt**
6. Należy odczekać aż RPI zainstaluje system i wykona konfigurację. Koniec tej operacji można rozpoznać po nazwie urządzenia, która brzmi: **"zmiento"**
7. Należy zalogować się na RPI i wykonać 2 komendy:
* `./bin/metium_install.sh `
* `./bin/openocd_install.sh`
8. Należy przejść do katalogu `/bat` i uruchomić skrypt **irsrestart** - program metium powinien rozpocząć pracę.
9. Należy wykonać zmianę nazwy hosta:
* `sudo nano /etc/hostname` i zmieniamy **zmiento** na naszą nową nazwę.
* `sudo nano /etc/hosts` - wiersz **127.0.1.1 zmiento** zmieniamy na **127.0.1.1 Nasza_Nowa_Nazwa**

Po zapisaniu zmieniona nazwa będzie dostępna po restartcie (komenda: `reboot`) 


### Ręczne wgrywanie firmware STM

Przykład:

plik należy przekopiować z dane.emadar.eu `/opt/firmware-dev/` do katalogu: `/root/openocd-code` bedzie tam wówczas plik np.  FW_2020-09-07__13_38_30.elf

uruchomienie: 
`cd openocd-code`
`./flash-dev.sh FW_2020-09-07__13_38_30.elf`

Po zakończonej instalacji zostanie wyświetlony komunikat: **Programing Finished**

