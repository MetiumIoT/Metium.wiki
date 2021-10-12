Metium posiada możliwość wykonania wykresów zależności pomiędzy amplitudą drgań i ich częstotliwością. 
Wykresy frequences są dostępne wyłącznie w module Wave. 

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
   - hamming - okno czasowe Hamminga (rozmycie widma na końcach),
   - hann - okno czasowe Hanninga
   - blackman - okno czasowe Blackmana,
* chart - sposób prezentacji wykresu: 
   - FFT - szybka transformacja Fouriera,
   - smooth FFT avr - wygładzenie szybkiej transformacji Fouriera,
   - raw wave - "surowy" sygnał, wyświetla przebieg danych w jednym rekordzie,
   - histogram - prezentacja w formie histogramu,
* lenght - długość okna czasowego / okna pomiarowego: 
   - 1 record (1024) - wyświetla dane z 1 ramki,
   - 2 record (2048) - wyświetla dane z 2 ramek,
   - 4 record (4096) - wyświetla dane z 4 ramek,
   - 8 record (8192) - wyświetla dane z 8 ramek,
   - 16 record (16392) - wyświetla dane z 16 ramek,
   - slice 64 step 64 - wyświetla ramke z przesunięciem o 64 ,
   - slice 256 step 64 - wyświetla ramke z przesunięciem o 64 ,
   - slice 1024 step 1024 - wyświetla ramke z przesunięciem o 1024 ,
   - avarage 1min - wyświetla wykres w postaci pionowej kreski pokazujące składowe z 1 min, od min do max.


Wykres frequences pozwala porównać na jednym wykresie więcej niż jedną ramkę (rekord). W tym celu należy zaznaczyć wybrany rekord następnie wygenerować wykres (**chart - frequences**). Następnie zamykamy ekran wykresu i zaznaczamy drugi wybrany rekord i znów wygenerować wykres (**chart - frequences**). Kolejne rekordy dodaje się do wykresu analogicznie. Maksymalna ilośc rekordów jaka może być wyświetlana to 8. UWAGA! Nie należy zaznaczać pierwszego rekordu do wykresu.
Nałożone dane na wykres z różnych rekordów można "wyczyścić" poprzez przejście np. do opcji Monitor.
## Ważne!
Podczas generowania wykresu frequences należy zwrócić uwagę na wybraną pozycję w Storage - musi zostać wybrana każda z wyjątkiem pierwszej z listy - w przeciwnym razie program nie wygeneruje wykresu informując komunikatem "**pred record not read**".