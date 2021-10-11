### Uruchomienie programu Irsmadar z parametrem
*  `-help`           : wyświetla dostępne parametry 
*  `-recorder`       : uruchamia irsmadar w trybie dla geofonu z przetwornikiem AC/CA 
*  `-norecorder`     : uruchamia irsmadar w trybie dla geofonu z wyłączonym pipe mock
*  `-stmuart`        : uruchamia irsmadar w trybie dla geofonu z przetwornikiem STM 
*  `-ads127`         : uruchamia irsmadar w trybie dla geofonu z przetwornikiem ADS127L01EVM 
*  `-stm3ch`         : recorder (512Hz 16bit *1024 *3 channels) stm via UART step > 10s
*  `-stm2k`          : recorder (2kHz 16bit* 1024 per frame) stm32 via UART 
*  `-stm1k`          : recorder (1kHz 16bit* 1024 per frame) stm32 via UART
*  `-recorder`       : recorder (512Hz 16 bit* 1024 per frame)stm32 via uart (mock on windows)
* `-stm10k`   : recorder (10kHz 16 bits) stm32 via uart (500000bps)
* `-stm30k`   : recorder (32678 16 bits) stm32 via uart (2000000bps)
* `-stm40k`    : recorder (40kHz 16 bits) stm32 via uart (2000000bps)
*  `-norecorder`     : only recorder base
*  `-mockwave`       : uruchamia program generujący sztuczne dane dla modułu wave
*  `-mock1scheduler` : uruchamia program generujący sztucznie dużą ilość danych z datą dnia poprzedniego

### Matematyczne generowanie danych
W metium istnieją 2 parametry danych testowych. Na win można uruchomić metium z parametrem:
* `-mock1l` dostajemy wtedy co 1s ramkę z jednego kanału, obecnie są to 3 sinusoidy, 50Hz, 38Hz i 0.2Hz, na życzenie można zmienić
* `-mock3l` dostajemy wtedy ramki na wszystkie 3 kanały, sygnał j.w.
Rodzaj sygnału jest zależny od ustawień w [Konfiguracji](https://github.com/MetiumIoT/Metium/wiki/Konfiguracja).

### Ważne !

**Po uruchomieniu irsmadar z parametrem należy pamiętać o wybraniu odpowiedniego generatora w konfiguracji, w przeciwnym razie program będzie rejestrował dane o wartości 0.**

### HELP - pomocnicze komendy programu

/opt/madar/irsmadar -help powoduje wyświetlenie dostępnych komend w programie:
*  `/opt/madar/irsmadar -ssl`       : transmisja https://
*  `/opt/madar/irsmadar -d`         : daemon (service)
*  `/opt/madar/irsmadar -quiet`     : quiet (not output)
*  `/opt/madar/irsmadar -verbose`   : default print messages
*  `/opt/madar/irsmadar -debug`     : print lots of debugging information
*  `/opt/madar/irsmadar -flood`     : server send KNOCK wit 100ms interval

