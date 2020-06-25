### Uruchomienie programu Irsmadar z parametrem
*  `-help`       : wyświetla dostępne parametry 
*  `-recorder`   : uruchamia irsmadar w trybie dla geofonu z przetwornikiem AC/CA 
*  `-norecorder` : uruchamia irsmadar w trybie dla geofonu z wyłączonym pipe mock
*  `-stmuart`    : uruchamia irsmadar w trybie dla geofonu z przetwornikiem STM 
*  `-ads127`     : uruchamia irsmadar w trybie dla geofonu z przetwornikiem ADS127L01EVM 
*  `-stm3ch`     : recorder (512Hz 16bit *1024 *3 channels) stm via UART step > 10s
*  `-stm2k`      : recorder (2kHz 16bit* 1024 per frame) stm32 via UART 
*  `-stm1k`      : recorder (1kHz 16bit* 1024 per frame) stm32 via UART
*  `-recorder`   : recorder (512Hz 16 bit* 1024 per frame)stm32 via uart (mock on windows)
*  `-norecorder` : only recorder base
*  `-mock1line` : mock dla irsmadar uruchomionego w trybie recorder (1kHz 16 bit) 1 linia co 1s
*  `-mock3line` : mock dla irsmadar uruchomionego w trybie recorder (1kHz 16 bit) 3 linie co 1s

### HELP - pomocnicze komendy programu

/opt/madar/irsmadar -help powoduje wyświetlenie dostępnych komend w programie:
*  `/opt/madar/irsmadar -ssl`       : transmisja https://
*  `/opt/madar/irsmadar -d`         : daemon (service)
*  `/opt/madar/irsmadar -quiet`     : quiet (not output)
*  `/opt/madar/irsmadar -verbose`   : default print messages
*  `/opt/madar/irsmadar -debug`     : print lots of debugging information
*  `/opt/madar/irsmadar -flood`     : server send KNOCK wit 100ms interval

