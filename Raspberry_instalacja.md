[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

# Ustawienia
## Data i godzina
Ustawienie czasu oraz strefy czasowej można przeprowadzić poprzez opcję w konfiguracji `dietpi-config` -> **5.Language/Regional Options -> 2.Timezone Location Setting**. Istnieje możliwość bezpośredniego ustawienia daty i godziny poprzez komendy:
* `date --set YYYY-MM-DD`
* `date --set HH:MM:SS`

## Serwer - dodatkowe oprogramowanie
```
apt-get install mc
apt-get install zip

```  
## Katalogi 
Należy założyć katalogi:
* /bat -    Do katalogu `/bat` wgrać skrypty :  [github](https://github.com/MetiumIoT/Metium/tree/master/install)
  [zip](http://emadar.eu/demo/irsbat.zip)

aby pobrać bezpośrednio na jednostkę centralną można posłużyć się poleceniem: 

` wget http://emadar.eu/demo/irsbat.zip`

* /opt/madar - dane + program irsmadar

# Struktura
* Program: ``/opt/madar/irsmadar``
* Katalog roboczy: ``/opt/madar/``
* Katalog ze skryptami: ``/bat``

## Autostart
Dodany zapis pozwala na to, by program uruchamiał się po restarcie raspberry:

/etc/rc.local  
```
/bat/irsrestart
```
## Biblioteki ssl i crypto
Należy stworzyć linki symboliczne (niezbędne do komunikacji z chmurą)
* `ln -s /usr/lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libcrypto.so`
* `ln -s /usr/lib/arm-linux-gnueabihf/libssl.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libssl.so`

## Sprawdzenie poprawności działania SSL
Aby sprawdzić prawidłowe działanie SSL można przeprowadzić poprzez wykorzystanie komendy `/opt/madar/irsmadar -ssl` w konsoli programu. 

Są dwa warianty statusu:

* `SSL enable`

oznacza to prawidłowe działanie SSL,

* `SSL enable error, try once more`

w przypadku nieskonfigurowania linków symbolicznych lub nie właściwej konfiguracji.


* firewall   - ???

## Włączenie UART

/dietpi/config.txt
```
#UART  //remove serial0 from cmdline.txt
dtoverlay=pi3-disable-bt
```

/dietpi/cmdline.txt
```
dwc_otg.lpm_enable=0 console=serial1,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```
## HELP - pomocnicze komendy programu

/opt/madar/irsmadar -help powoduje wyświetlenie dostępnych komend w programie:
*  /opt/madar/irsmadar -ssl       : transmisja https://
*  /opt/madar/irsmadar -d         : daemon (service)
*  /opt/madar/irsmadar -quiet     : quiet (not output)
*  /opt/madar/irsmadar -verbose   : default print messages
*  /opt/madar/irsmadar -debug     : print lots of debugging information
*  /opt/madar/irsmadar -flood     : server send KNOCK wit 100ms interval
