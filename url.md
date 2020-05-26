# Metium dla geofonów
## Uruchamianie
1. Uruchomienie programu w trybie rejestracji sygnału ciągłego wymaga podania parametrów ([Uruchamianie z parametrem](https://github.com/MetiumIoT/Metium/wiki/Uruchomienie-programu-Irsmadar-z-parametrem)):
   *  `-recorder`   : uruchamia irsmadar w trybie dla geofonu z przetwornikiem AC/CA 
   *  `-stmuart`    : uruchamia irsmadar w trybie dla geofonu z przetwornikiem STM 
   *  `-ads127`     : uruchamia irsmadar w trybie dla geofonu z przetwornikiem ADS127L01EVM 
1. Pojawia się menu dedykowane dla geofonów:
   * [**Monitor**](https://github.com/MetiumIoT/Metium/wiki/Monitor) - wyświetlane są aktywne linie (dołączone sensory): podstawowe parametry z odczytów oraz graficzny przebieg sygnału. 
   * [**Storage Wave**](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec)) - baza z danymi pomiarowymi. 
   * [**Computer**](https://github.com/MetiumIoT/Metium/wiki/Computer) - moduł narzędziowy do analizy zebranych danych
## Dane startowe
1. Wprowadzić w opcji: **Discreet - sensor** odpowiednią liczbę [sensorów](https://github.com/MetiumIoT/Metium/wiki/Sensor), dla każdej linii odrębnie. 
1. Uzupełnić dane użytkowników i konfiguracji [Administracja](https://github.com/MetiumIoT/Metium/wiki/Administracja)

## Dane
1. Dane z pomiarami zapisują się w bazie [Storage Wawe](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec)).
   *  zapisuje się sygnał surowy 
   *  obliczane są parametry typu rms, częstotliwość i wpisywana raz na rekord #125.  
   *  baza wave to rekord z 1024 wartościami 
1. Równocześnie dane zapisują się w bazie [Storage Discrete](https://github.com/MetiumIoT/Metium/wiki/Storage-Discreet-(database-meas)).
   *  obliczone wartości (min-max, rms, frequency) kopiowane są do bazy discrete. 
   *  baza discreet ma 6 wartości na rekord. 

## Przydatne wykresy i zestawienia
Opis ogólny zestawień [Raporty](https://github.com/MetiumIoT/Metium/wiki/Raporty-Wave).

Szczególnie przydatne:
* eksport danych pomiarowych **Wave - raporty - csv report** 
* **Wave - chart - Value** [Chart-Value](https://github.com/MetiumIoT/Metium/wiki/Chart---Value)