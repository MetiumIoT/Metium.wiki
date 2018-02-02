[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
# Program Metium
W celu uruchomieniu programu na Raspberry należy pobrać go i odpowiednio skonfigurować
## 5.Struktura
* Program: ``/opt/madar/irsmadar``
* Katalog roboczy: ``/opt/madar/``
* Katalog ze skryptami: ``/bat``
## Skrypty instalacyjne

# Ustawienia
## 1.Data i godzina
Ustawienie czasu oraz strefy czasowej można przeprowadzić poprzez opcję w konfiguracji `dietpi-config` -> **5.Language/Regional Options -> 2.Timezone Location Setting**. Istnieje możliwość bezpośredniego ustawienia daty i godziny poprzez komendy:
* `date --set YYYY-MM-DD`
* `date --set HH:MM:SS`

## 2.Zmiana nazwy urządzenia 

Jeśli chcemy zmienić nazwę hosta, wystarczy edytować dwa pliki.

* `sudo nano /etc/hostname` i zmieniamy **dietpi** na naszą nową nazwę. Zapisujemy i zamykamy plik(ctrl+x)

* `sudo nano /etc/hosts` - wiersz **127.0.1.1 dietpi** zmieniamy na **127.0.1.1 Nasza_Nowa_Nazwa**

## 3.Serwer - dodatkowe oprogramowanie
```
apt-get install mc
apt-get install zip

```  
## 4.Katalogi 
Należy założyć katalogi:
* /bat -    Do katalogu `/bat` wgrać skrypty :  [github](https://github.com/MetiumIoT/Metium/tree/master/install)
  [zip](http://emadar.eu/demo/irsbat.zip)

aby pobrać bezpośrednio na jednostkę centralną można posłużyć się poleceniem: 

` wget http://emadar.eu/demo/irsbat.zip`

* /opt/madar - dane + program irsmadar

## 5.Struktura
* Program: ``/opt/madar/irsmadar``
* Katalog roboczy: ``/opt/madar/``
* Katalog ze skryptami: ``/bat``

## 6.Autostart
Dodany zapis pozwala na to, by program uruchamiał się po restarcie raspberry:

/etc/rc.local  
```
/bat/irsrestart
```
## 7.Biblioteki ssl i crypto
Należy stworzyć linki symboliczne (niezbędne do komunikacji z chmurą)
* `ln -s /usr/lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libcrypto.so`
* `ln -s /usr/lib/arm-linux-gnueabihf/libssl.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libssl.so`

## 8.Sprawdzenie poprawności działania SSL
Aby sprawdzić prawidłowe działanie SSL można przeprowadzić poprzez wykorzystanie komendy `/opt/madar/irsmadar -ssl` w konsoli programu. 

Są dwa warianty statusu:

* `SSL enable`

oznacza to prawidłowe działanie SSL,

* `SSL enable error, try once more`

w przypadku nieskonfigurowania linków symbolicznych lub nie właściwej konfiguracji.


* firewall   - ???

## 9.Włączenie UART

/dietpi/config.txt
```
#UART  //remove serial0 from cmdline.txt
dtoverlay=pi3-disable-bt
```

/dietpi/cmdline.txt
```
dwc_otg.lpm_enable=0 console=serial1,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```
**Winsen MH-Z19**

/bat/irsrestart.txt

```
/bat/irsstart
```

/bat/irsstart.txt

```
if [ ! -L /dev/ttyAMA0 ]; then
        echo "ok"
        ln -s -T /dev/ttyS1 /dev/ttyAMA0
fi
```
## HELP - pomocnicze komendy programu

/opt/madar/irsmadar -help powoduje wyświetlenie dostępnych komend w programie:
*  /opt/madar/irsmadar -ssl       : transmisja https://
*  /opt/madar/irsmadar -d         : daemon (service)
*  /opt/madar/irsmadar -quiet     : quiet (not output)
*  /opt/madar/irsmadar -verbose   : default print messages
*  /opt/madar/irsmadar -debug     : print lots of debugging information
*  /opt/madar/irsmadar -flood     : server send KNOCK wit 100ms interval
