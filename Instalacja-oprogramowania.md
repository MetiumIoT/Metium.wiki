[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
# W celu uruchomienia programu na Raspberry należy pobrać go i odpowiednio skonfigurować

## Struktura
* Program: ``/opt/metium/irsmadar``
* Katalog roboczy: ``/opt/metium/``
* Katalog ze skryptami: ``/bat``

### Skrypty instalacyjne
Są do pobrania w dwóch formatach:
* Repozytorium na [GitHub](https://github.com/MetiumIoT/Metium/tree/master/install)
* Bezpośrednio z serwera  [zip](http://emadar.eu/demo/irsbat.zip)

### Program 
Po uruchomieniu skryptu `\bat\irsupdate` do katalogu `\opt\metium` zostaje wgrany program. Komenda ta służy również do upgrade'u wersji (bez starty danych)

### Autostart
W przypadku ponownego uruchomienia maszyny warto zadbać aby program sam się uruchamiał
Do katalogu `/etc/rc.local` dodajemy linię
```
/bat/irsrestart
```
# Przydatne ustawienia

### 1.Data i godzina
Ustawienie czasu oraz strefy czasowej można spowoduje wiarygodne czasy zebranych pomiarów. Dla systemu DietPi `dietpi-config` -> **5.Language/Regional Options -> 2.Timezone Location Setting**. 
Istnieje możliwość bezpośredniego ustawienia daty i godziny poprzez komendy:
* `date --set YYYY-MM-DD`
* `date --set HH:MM:SS`

### 2.Zmiana nazwy hosta

Ułatwia zarządzanie na routerze, edytujemy pliki:

* `sudo nano /etc/hostname` i zmieniamy **dietpi** na naszą nową nazwę.

* `sudo nano /etc/hosts` - wiersz **127.0.1.1 dietpi** zmieniamy na **127.0.1.1 Nasza_Nowa_Nazwa**

### 3.Dodatkowe oprogramowanie ułatwiające zarządzanie
```
apt-get install mc
apt-get install zip
```  
### 7.Biblioteki ssl i crypto
Istotny punkt w celu konfiguracji i synchronizacji programu z chmurą
Należy stworzyć linki symboliczne (niezbędne do komunikacji z chmurą)
* `ln -s /usr/lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libcrypto.so`
* `ln -s /usr/lib/arm-linux-gnueabihf/libssl.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libssl.so`

### 8.Sprawdzenie poprawności działania SSL
Aby sprawdzić prawidłowe działanie SSL można przeprowadzić poprzez wykorzystanie komendy `/opt/madar/irsmadar -ssl` w konsoli programu. 

Są dwa warianty statusu:

* `SSL enable`

oznacza to prawidłowe działanie SSL,

* `SSL enable error, try once more`

w przypadku nieskonfigurowania linków symbolicznych lub nie właściwej konfiguracji.


* firewall   - ???

### 9.Auto ssh

Na RPI należy zainstalować auto ssh

`sudo apt-get install autossh ssh`

Odinstalowanie:

`sudo apt-get remove autossh ssh`

**SSH-KEY**

`ssh-keygen`

`Generating public/private rsa key pair.`

`Enter file in which to save the key (/root/.ssh/id_rsa): `

`Enter passphrase (empty for no passphrase): *leave empty*`

`Enter same passphrase again: *leave empty*`

**Enable the tunnel on boot**

`sudo nano /etc/rc.local`
`autossh -M 10984 -N -f -o "PubkeyAuthentication=yes" -o "PasswordAuthentication=no" -i /root/.ssh/nopwd -R 6666:localhost:22 remy@middleman -p 2222 &`


ovh3

https://raymii.org/s/tutorials/Autossh_persistent_tunnels.html

**Automatyczne wprowadzanie hasła ssh**

`apt-get install sshpass`

`sshpass -p "YOUR_PASSWORD" ssh -o StrictHostKeyChecking=no YOUR_USERNAME@SOME_SITE.COM:2400`

Stack overflow https://stackoverflow.com/questions/12202587/automatically-enter-ssh-password-with-script


### 10.Open VPN
Pozwala na zestawienie połączenia pomiędzy serwerem a urządzeniem rasberry.
Wywołanie z poziomu serwera: `ssh root@IP_RPI`
### Na serwerze ###
generowanie certyfikatu dla klienta na serwerze:

```
cd /etc/openvpn/openvpn-ca			
source vars
./build-key nazwa_klucza
cd /etc/openvpn/client-configs
./make_config.sh nazwa_klucza
```
zostanie wygenerowany plik `nazwa_klucza.ovpn` z kluczami i certyfikatami
### Na rasberry ###
Plik `nazwa_klucza.ovpn` wgrywamy na RPi do `/etc/openvpn/`, zmieniamy rozszerzenie na `nazwa_klucza.conf` następnie uruchamiamy:
`systemctl enable openvpn@nazwa_klucza.service`
Komendy
```
systemctl stop openvpn@nazwa_klucza.service
systemctl start openvpn@nazwa_klucza.service
```
odpowiadają za uruchamianie i zatrzymywanie procesu
logowanie `ssh root@IP_RPI`
gdzie: IP_RPI - numer IP podawany w momencie ustawienia VPN na serwerze
IP_RPI odszukujemy w pliku `/etc/openvpn/openvpn.log` po 1. uruchomieniu VPN'a

Autostart openvpn'a otrzymujemy otwierając plik `/etc/default/openvpn`
Odkomentować  wiersz `AUTOSTART="all"`. Zapisać i zamknąć. Zrestartować system.
Instalacja na RPi
apt-get install openvpn

Przyporządkowanie nazwy hosta do IP odbywa się po stronie serwera w pliku `/etc/hosts`. Dopisujemy wiersz:
`10.8.0.1    moja_nazwa`


## 11.Włączenie UART
(istotne w przypadku konfiguracji z czujnikami CO2 lub pyłów)

**CO2**

/dietpi/config.txt

#-------SoundCard-------

#UART //remove serial0 from cmdline.txt
```
dtoverlay=pi3-disable-bt
```

/dietpi/cmdline.txt
```
console=serial1,115200 console=tty1
```
/dietpi/config.txt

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
### 12.Minicom
```
minicom -b 230400 -D/dev/ttyAMA0
```

### 13.TensorFlow

#### Instalacja:
```bash
# instalacja Python 3 z potrzebnymi pakietami
sudo apt update
sudo apt-get install python3-numpy python3-dev python3-pip python3-wheel
# instalacja TensorFlow nightly w wersji na Raspberry
pip3 install --upgrade https://ci.tensorflow.org/view/Nightly/job/nightly-pi-python3/lastSuccessfulBuild/artifact/output-artifacts/tensorflow-1.8.0-cp34-none-any.whl
```
Najnowsza wersja nightly (aktualnie nie ma release dla Raspberry) do instalacji znajduje się [na serwerze CI TensorFlow](https://ci.tensorflow.org/view/Nightly/job/nightly-pi-python3/).

#### Weryfikacja instalacji:
Wywołanie Pythona z basha: `python3` <br>
Następnie w interaktywnej konsoli Pythona:
```python
import tensorflow as tf
hello = tf.constant('Hello, TensorFlow!')
sess = tf.Session()
print(sess.run(hello))
```
Jeśli TensorFlow działa poprawnie powinien wyświetlić `b'Hello, TensorFlow!'`.


### 14. Zmiana MAC adresu WiFi

The new WIFI MAC address must be changed on two places:
- MAC must be changed in file /etc/udev/rules.d/70-persistent-net.rules
- MAC must be changed in /etc/modprobe.d/xradio_wlan.conf

### 15. Uruchomienie programu Irsmadar z parametrem
*  `/opt/madar/irsmadar -help`       : wyświetla dostępne parametry 
*  `/opt/madar/irsmadar -recorder`   : uruchamia irsmadar w trybie dla geofonu z przetwornikiem AC/CA 
*  `/opt/madar/irsmadar -norecorder` : uruchamia irsmadar w trybie dla geofonu z wyłączonym pipe mock
*  `/opt/madar/irsmadar -stmuart`    : uruchamia irsmadar w trybie dla geofonu z przetwornikiem STM 
*  `/opt/madar/irsmadar -ads127`     : uruchamia irsmadar w trybie dla geofonu z przetwornikiem ADS127L01EVM 
    


# HELP - pomocnicze komendy programu

/opt/madar/irsmadar -help powoduje wyświetlenie dostępnych komend w programie:
*  `/opt/madar/irsmadar -ssl`       : transmisja https://
*  `/opt/madar/irsmadar -d`         : daemon (service)
*  `/opt/madar/irsmadar -quiet`     : quiet (not output)
*  `/opt/madar/irsmadar -verbose`   : default print messages
*  `/opt/madar/irsmadar -debug`     : print lots of debugging information
*  `/opt/madar/irsmadar -flood`     : server send KNOCK wit 100ms interval

# Instalacja sterowników desktop dla ADS127L01EVM 
sterowniki należy pobrać i zainstalować ze strony:
http://www.ti.com/tool/ADS127L01EVM

przy problemach z driverami należy je doistalować ręcznie. Po wybraniu "bulk device" należy wyszukać ręcznie sterownika, który znajduje się w:

C:\Program files(x86)\Texas Instruments\DSEvalSW\Drivers


# Procedura naprawy zawieszonej karty (spowodowanej autostartem metium)

1. Podłączyć do komputera z systemem linux kartę pamięci
2. Na partycji rootfs są zapisane wszystkie pliki systemowe. Należy ją zamontować jeśli nie zrobi się to automatycznie.
3. Odszukać plik /etc/rc.local
4. Zakomentować (z uprawienieniami root) linię dotyczącą startu metium:
#/bat/irstart
5. Zapisać zmiany i podłączyć kartę do RasPi