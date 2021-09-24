[Home](https://github.com/MetiumIoT/Metium/wiki) 
* host name - nazwa jednostki centralnej w Metium widoczna w prawym górnym rogu programu
* host num - numer hosta, który niezbędny jest przy połączeniu chmurowym lub przy uruchamianiu czujników STM zawiera się informacja w MAC adresie

* _radio_ - numer kanału do wyboru, na przykład: **RFM69W channel: 1**

możliwe jest zasymulowanie generowania danych ustawiając pipe mock

Uruchomienie zasymulowanego sygnału związane jest również z zastosowaniem odpowiedniego rozruchowego parametru w przypadku konieczności wygenerowania danych pochodzących z drgań hej [Uruchomienie programu Irsmadar z parametrem](https://github.com/MetiumIoT/Metium/wiki/Uruchomienie-programu-Irsmadar-z-parametrem)

* _generator_ - ustawienie rodzaju generowanego symulowanego sygnału dla bazy **Storage Wave**
W projektowanym systemie przewidziano następujące możliwości generowania sygnału wibroakustycznego metodami matematycznymi:

    * 38Hz sinus - generuje sygnał o następujących parametrach: RMS (średnia kwadratowa) - 8,49, min-max (amplituda) - 24, częstotliwość: 128Hz,
    * 38Hz + 50Hz - generuje sygnał o następujących parametrach: RMS (średnia kwadratowa) - 9,5, min-max (amplituda) - ok. 36, częstotliwość: 128Hz,
    * 38Hz Rectange - generuje sygnał o następujących parametrach: RMS (średnia kwadratowa) - 12, min-max (amplituda) - 24, częstotliwość: 128Hz,
    * cyclic wave
    * noise
    * SOS -  sygnał składający się z 12 etapów, pierwsze 6 trwa 0.2s, ostatni 1.5s, reszta 0.6s naprzemiennie przełączane są generatory 1 i 2 (analogia do nadawania kodem Morsea SOS)
    * IOIO

* _version_ - wybranie wersji powoduje widok programu, w którym są dostępne tylko niezbędne funkcje (**simple**), lub wszystkie dostępne w programie (**professional**)

* _proxy_ połączenia z chmurą w celu gromadzenia danych - [Podłączenie systemu Metium IRS do chmury](http://metium.blogspot.com/2017/06/podaczenie-systemu-irs-do-chmury.html),

* _sms server_ / _SMTP host_ połączenia z serwerem poczty elektronicznej oraz serwisem SMS w celu niezwłocznego  przekazywania powiadomień użytkownikowi -  [Wysyłanie pocztą elektroniczną wiadomości krytycznych](http://metium.blogspot.com/2017/08/wysyanie-poczta-elektroniczna.html). 

* _tensorflow host_ - adres URL serwera ML dla uruchomienia funkcji [Neurale](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec)#neurale)-Flask

Ponadto możliwe jest powiadamianie **SMS** wykorzystując pocztę email poprzez wpisanie na **edycji operatora** w polu **email** adres np. **+48601446500@text.plusgsm.pl**