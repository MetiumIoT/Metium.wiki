Jest to przeliczenie surowych danych o liniowy współczynnik w celu uzyskania pomiarów w danej jednostce np. [V]

## Ustawienie:

Pojedynczym rekordzie w bazie recordera
We wszystkich rekordach wykorzystując opcję repair data

W zakładce sensor -> edycja -> alarmy -> Factor 1

## Oczekiwane działanie
Factor ma przeliczać "na stałe" parametry sygnału tz. min-max, amplitude, rms itp. Surowe dane zostaną przeliczone dopiero na wykresie. Wykres values oraz frequency powinny pokazywać dane z uwzględnieniem parametru factor
Jeżeli factor jest ustawiony bezpośrednio w sensorze, nowo pojawiające się rekordy mają uzupełniony ten parametr.