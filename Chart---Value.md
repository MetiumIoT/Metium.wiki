Metium daje możliwość wygenerowania wykresu zebranych w czasie wartości - służy do tego wykres **Value**. Wykres Value prezentuje nie tylko odczyty wartości sensora w danym czasie, ale także wartości przeliczone takie jak np. średnia. 

Zależnie od wybranego **swap menu** opcję można wywołać:
- Wave: **Storage - chart - value** 
- Discrete: **Chart - Value**

Wykres **Value** prezentuje wartości wskazań sensora - zależnie od czujnika może to być np. mierzona temperatura, poziom CO2, częstotliwość drgań, amplituda drgań, długość fali. Dla poszczególnych sensorów prezentowane na wykresie są następujące dane:
- geofon:
  - Wave - długość fali,
  - Training - oznaczone rekordy,
  - RMS - wartość skuteczna,
  - Amplit - amplituda drgań,
  - Frequency - częstotliwość drgań,
- czujnik temperatury
  - temperatura w stopniach Celsiusza,
  - account 1..3 - wybrane w **Sensor - edycja - alarmy** w polach *mode account* współczynniki, które są obliczane dla danego odczytu


### Poruszanie się po wykresie 

Na wygenerowanym wykresie możliwe jest przemieszanie się poprzez przesuwanie za pomocą myszy (lewy przycisk) w lewo lub w prawo. Możliwe jest przybliżenie i oddalenie widoku wykresy za pomocą rolki myszy (scroll). Ponadto na samym wykresie znajdują się przyciski nawigacyjne, które są odpowiedzialne za:

* left - przejście do najbliższego oznaczonego trainingu na wykresie w tył w czasie
* Up - przesunięcie wykresu do góry,
* Max - pomniejszenie wykresu/powiększenie skali w celu prezentacji wartości maksymalnych,
* Lock - zablokowanie zmiany skali - pozwala to na pozostawienie tej samej skali podczas poruszania się po wykresie,
* Min - powiększenie wykresu/pomniejszenie skali w celu prezentacji wartości minimalnych,
* Down - przesunięcie wykresu na dół,
* right - przejście do najbliższego oznaczonego trainingu na wykresie na przód w czasie.

### Edycja w bazie z poziomu Chart

Na wygenerowanym wykresie możliwe jest dokonanie **edycji** pozycji w **Storage** poprzez przytrzymanie w wybranym punkcie lewego przycisku myszy, co spowoduje otwarcie okna [Chart Mark](https://github.com/MetiumIoT/Metium/wiki/Chart-mark) umożliwiającego wprowadzenie zmian tj.: oznaczenie **trainingu**, **predict**.
W przypadku oznaczania trainingiem oznaczenie kodem startu i stopu powoduje wyświetlenie na wykresie pionowej kreski:
* zielona start 
* czerwona stop

### Oznaczanie treningów
Treningi prócz jednoznacznego określenia wartości danej sekundy (wpisanie wartości trening do rekordu) można oznaczać grupowo (`??1` - `??2` jako start stop zakresu) oraz dokładną pozycję krótkiego wydarzenia w dźwięku (wartość `phase` - czyli dokładna milisekunda oznaczająca start wydarzenia w danym rekordzie). Można oznaczyć do 2 wydarzeń w jednym rekordzie.

Wartość `phase` najłatwiej ustalić z poziomu oznaczania treningów na wykresie [chart-values](https://github.com/MetiumIoT/Metium/wiki/Chart---Value).

Miejscem, w którym można aktualizować oznaczenia treningów jest **Computer**, w którym jak zaznaczymy rekordy np. **1d% non quite** i wybierzemy opcję `training` - baza treningów powinna się zaktualizować o te wartości.