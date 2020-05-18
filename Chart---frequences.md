Metium posiada możliwość wykonania wykresów zależności pomiędzy amplitudą drgań i ich częstotliwością. 
Wykresy frequences są dostępne wyłącznie w wariancie MREC. 

Generowanie wykresu znajduje się w opcji **Storage - chart - frequences**.
Aby skorzystać z tej opcji należy w pierwszej kolejności zaznaczyć rekord (ramkę), z którego ma być wykonany wykres. 
Wykres pokazuje wartości amplitudy drgań przy danej częstotliwości w jednej ramce. 
Dane z tej ramki można dodatkowo przedstawić na tym wykresie w inny sposób. W tym celu należy w lewym, górnym rogu kliknąć w *hamburgera* .

Pod *hamburgerem* dostępne są następujące opcje:

* [] log scale - zaznaczenie spowoduje przedstawienie danych w postaci skali logarytmicznej {+?+} 
* filter - możliwość zastosowania jednego z czterech filtrów wykresu:
   - [_____] - brak filtra,
   - down - średnia wykładnicza, efektem jest też filtrowanie,
   - fir 50 - filtr usuwający częstotliwość 50hz (sieć), wzmacnia niskie częstotliwości i ma częstotliwość odcięcia na poziomie 450Hz, filtr typu **fir** o długości 80, wycina *50Hz*, obcina powyżej *450Hz*, lekko podbija poniżej *40Hz*
   - sinc - filtr  1−Z^5^  dolnoprzepustowy, jest opisany w *ADS127L01*
* window - możliwość wyboru wariantu [okna czasowego](https://pl.wikipedia.org/wiki/Okno_czasowe) :
   - rectangle - okno prostokątne - *domyślne*,
   - hamming - okno czasowe Hamminga,
   - blackman - okno czasowe Blackmana,
* smooth FFT - wygładzenie szybkiej transformacji Fouriera : 
   - [_____] - *domyślne*,
   - avr - {+???+}
   - not FFT - wyświetla przebieg danych w jednym rekordzie (raw data)

Wykres frequences pozwala porównać na jednym wykresie więcej niż jedną ramkę (rekord). W tym celu należy zaznaczyć pierwszy wybrany rekord następnie wygenerować wykres (**chart - frequences**). Następnie zamykamy ekran wykresu i zaznaczamy drugi wybrany rekord i znów wygenerować wykres (**chart - frequences**). Kolejne rekordy dodaje się do wykresu analogicznie.
Nałożone dane na wykres z różnych rekordów można "wyczyścić" poprzez przejście np. do opcji Monitor.
## Ważne!
Podczas generowania wykresu frequences należy zwrócić uwagę na wybraną pozycję w Storage - musi zostać wybrana każda z wyjątkiem pierwszej z listy - w przeciwnym razie program nie wygeneruje wykresu informując komunikatem "**pred record not read**".