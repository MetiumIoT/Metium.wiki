Po przejściu do Storage Wave przejście do szczegółów rekordu możliwe jest poprzez wybranie pozycji na liście i kliknięcie edycji.
wyświetlone zostanie okno wybranego rekordu, gdzie znajdują się pola:
* **number** - numer rekordu w bazie
* **data i godzina rozpoczęcia pomiaru** - data wg zegara rejestratora RPi 
* **data i godzina zakończenia pomiaru**
* **sensor** - ID czujnika
* **gatunek** - ID przypisane do wybranego dla danego typu czujnika gatunku sensora
* **line** - numer wejścia
* **MAC** MAC adres czujnika
* **count** - liczba zarejestrowanych pomiarów
* **disabled** - zaznaczony znacznik powoduje wyłączenie pomiaru przy zestawieniach i wykresach
* **[Factor](https://github.com/MetiumIoT/Metium/wiki/Factor)** - wartość faktor (współczynnik przeliczenia wartości do wartości fizycznie rejestrowanych, widoczne na wykresie)
* **v1 - v50** - wartości pomiaru zebrane przez czujnik (wewnętrznie jest ich 1024, wszystkie wartości można uzyskać poprzez [raporty](https://github.com/MetiumIoT/Metium/wiki/Raporty-Wave))
* **training** - wpisanie wartości w pole wskazuje na pomiar potrzebny do ML, zapisy widoczne będą również w module [Computer](https://github.com/MetiumIoT/Metium/wiki/Computer) jako database [training]
* **predict** - wartość importowana z ML
* **t1-t16** - wartości pomocnicze


## **Magnitude** - wielkości obliczane dla całego rekordu
* **max-min** - różnica pomiędzy wartością maksymalną a minimalną
* **RMS** - średnia kwadratowa z ramki, w obliczenia uwzględniony jest współczynnik przeliczający factor, co pozwala na odniesienie do wartości fizycznych (napięcia) 
* **I frequency** - pierwsza częstotliwość, największa wybrana po wykonaniu FFT (otrzymujemy spektrum częstotliwości)
* **II frequency** - druga częstotliwość, druga z największych wybrana po wykonaniu FFT 
* **I Amplitude** - pierwsza amplituda
* **II Amplitude** - druga amplituda
* **Kurtosis** - współczynnik podobieństwo do rozkładu normalnego (0 - rozkład normalny)
* **FFT Energy** - energia FFT
* **i-Kaz**


Powród do [Storage Wave](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec))
