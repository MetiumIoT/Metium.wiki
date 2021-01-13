[Wave <<](https://github.com/MetiumIoT/Metium/wiki/Wave-module)

**Monitor** jest to opcja dostępna w module Wave, która odpowiada za wyświetlanie aktualnie rejestrowanych danych. Zapisy prezentowane są w tabeli składającej się z następujących kolumn:
1. **Time**- data i godzina wystąpienia pomiaru. Cyfra (**1, 2** lub **3**) poprzedzająca datę i godzinę wskazuje linię pomiaru.
2. **RMS**- wartość RMS.
3. **min-max** - wartość min-max.
4. **Freq** - frequency - wartość częstotliwości.
5. **Chart** - Wykres jednej sekundy rekordu, zakres wykresu jest dynamiczny. 
   - _Kliknięcie na pasku opisu powoduje przełączenie rodzaju wykresu:_ 
     - **AMDF** - (Average Magnitude Difference Function) Funkcja średniej wielkości różnicy  ([AMDF](https://sound.eti.pg.gda.pl/student/eim/synteza/leszczyna/index_ang.htm))
     - **Line** - bieżący zapis 
     - **FFT** -transformata Fouriera
   - Duża pogrubiona liczba oznacza "przeskalowanie" wykresu, dopasowanie, by amplituda mieściła się w przewidzianym oknie.
   - Minimalna i maksymalna amplituda jest wskazywana przez małe liczby - odpowiednio pod i nad wykresem po lewej stronie.

Wykres przedstawionej pozycji posiada przypisany kolor, który jest przypisany odpowiednio dla kanału.

* Line1 jest oznaczony kolorem granatowym
* Line2 jest oznaczony kolorem żółtym
* Line3 jest oznaczony kolorem różowym.

6. **Training** - oznaczanie bieżącej wartości trainingiem o wartości 1.


**Freeze** - funkcja umożliwia czasowe zablokowanie obrazu przedstawianego w postaci bieżących wykresów (aktywowanie funkcji spowoduje wyświetlanie nagłówków tabeli monitor na czerwono)