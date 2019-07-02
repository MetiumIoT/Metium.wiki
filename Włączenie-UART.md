### Włączenie UART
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

**Wyłączanie terminala UART**

Rozwiązanie problemu zajętego uarta

Wyłączanie serwisów (uruchamiane jako root):
```
systemctl stop serial-getty@ttyAMA00.service
systemctl disable serial-getty@ttyAMA0.service
```

Usunięcie linii z pliku cmdline
```
dtoverlay=pi3-miniuart-bt
```