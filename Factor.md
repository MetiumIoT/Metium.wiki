Faktor jest parametrem przez który przeliczane są surowe dane o liniowy współczynnik w celu uzyskania pomiarów w danej jednostce np. [V]

## Ustawienie
Faktor ustawia się w opcji **Discreet module - Storage - sensor - edycja - alarmy** w polu **Factor**. 
Od momentu ustawienia faktora dla danego sensora wartość faktora zapisywana jest w każdym rekordzie w polu **factor** a odpowiednie wartości są przeliczone.
Możliwe jest także:
* ustawienie w pojedynczym rekordzie w bazie Wave,
* uzupełnienie we wszystkich rekordach wykorzystując opcję **repair data**

## Oczekiwane działanie
Factor przelicza "na stałe" parametry sygnału tz. min-max, amplitude, rms itp. Surowe dane zostają przeliczone dopiero na wykresie. Wykres **values** oraz **frequency** pokazuje dane z uwzględnieniem parametru **factor**.

W jaki sposób przeliczane są dane z uwzględnieniem factora?
* Jeżeli zbierane są wskazania dyskretne (Discreet module) czyli np. temperatura, CO2 itp to wówczas faktor uzupełniany jest w każdym rekordzie w polu **FACTOR** i odpowiednie wartości w danym rekordzie są przeliczone.
* Jeżeli natomiast zbierane dane są falowe (Wave module) czyli np. dane z geofonu, wówczas faktor uzupełniany jest w każdym rekordzie w polu **factor** natomiast po zmianie modułu na **Discreet module** w rekordach przeliczonych z danych falowych pole **FACTOR** pozostaje puste ponieważ zostały one przeliczone z uwzględnieniem faktora zapisanego w bazie **Wave module** (w innym przypadku dane falowe zostałyby przeliczone w module Discreet module po raz drugi).

## Jednostka factor:
`[X/ADC]` gdzie [X] to np [V], czy [m/s] w zależności od tego co ma być liczone.

wartości wyjściowe wynoszą: ADC\*0.01\*factor