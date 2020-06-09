Opcja **Computer** znajduje się w module **Discreet - Storage** w górnym menu na liście opcji **operacje**.

Computer umożliwia wykonanie szeregu obliczeń na pomiarach z wybranego sensora, z określonego przedziału czasu. Możliwe jest przykładowo uzyskanie różnych danych statystycznych jak maksymalnej i minimalnej wartości odczytu, średniej arytmetycznej, wariancji, współczynników korelacji liniowej Pearsona itp.

Pulpit roboczy opcji **Computer** składa się z belki parametrów oraz wyświetlacza prezentującego pożądane dane. Na belce parametrów znajdują się do wyboru następujące opcje:
* **from** ... **till** - określenie czasookresu za który mają być analizowane dane - możliwość ustawienia zakresu z dokładnością do sekundy,
* **database** z opcjami do wyboru: 
  * **discreet measure** - 
  * **discreet FFT** - 
  * **wave magnitude** - 
* **sensor** - określenie, z którego sensora będą analizowane dane
* KLAWISZE, które generują określony zestaw danych:
  * **statistic** - określone wartości statystyczne, 
  * **regresions** - współczynniki dotyczące regresji,
  * **kmeans** - współczynniki dotyczące grupowania,
  * **Density** - współczynniki dotyczące gęstości, 
  * **Working** - współczynniki dotyczące pracy.
  * **_clear_** - klawisz czyszczący wyświetlone wcześniej dane.

## Statistic
Klawisz **Statistic** oblicza określone wartości statystyczne dla poszczególnych odczytów z czujnika jak np. temperatura, wilgotność, poziom CO2 przypisanych do odpowiednich "V" (V1, V2, V3). W ramach obliczeń statystycznych możliwe jest obliczenie następujących wartości:
* **count** - liczba pomiarów na których dokonano obliczeń,
* **minimum** - wartość [minimalna](https://pl.wikipedia.org/wiki/Funkcje_minimum_i_maksimum) w całym zbiorze,
* **maximum** - wartość [maksymalna](https://pl.wikipedia.org/wiki/Funkcje_minimum_i_maksimum) w całym zbiorze,
* **mean** - [średnia arytmetyczna](https://pl.wikipedia.org/wiki/%C5%9Arednia_arytmetyczna),
* **variati** - [wariancja](https://pl.wikipedia.org/wiki/Wariancja).

## Regression
Klawisz **Regression** oblicza określone wartości [regresji liniowej](https://pl.wikipedia.org/wiki/Regresja_liniowa) dla odczytów przypisanych do V3 takich jak np. temperatura czy poziom CO2.
W ramach obliczeń możliwe jest określenie regresji poprzez:
* **count** - liczba pomiarów na których dokonano obliczeń,
* **Ax** i **B** - parametry _a_ i _b_ określające funkcję liniową opisaną wzorem _y=ax+b_,
* **Pears** - [współczynnik korelacji liniowej Pearsona](https://pl.wikipedia.org/wiki/Wsp%C3%B3%C5%82czynnik_korelacji_Pearsona).

## Kmeans
Klawisz **Kmeans** pozwala określić współczynniki dotyczące grupowania:
* **A:=[a<sub>1</sub>,a<sub>2</sub>,a<sub>3</sub>]** 
* **B:=[b<sub>1</sub>,b<sub>2</sub>,b<sub>3</sub>]** 


## Density
Klawisz **Density** oblicza określone wartości statystyczne związane z gęstością. Dla poszczególnych odczytów z czujnika jak np. temperatura, wilgotność, poziom CO2 przypisanych do odpowiednich "V" (V1, V2, V3). W ramach obliczeń  możliwe jest uzsykanie następujących wartości:
* **count** - liczba pomiarów na których dokonano obliczeń,
* **przedział**,
* **[dominanta](https://pl.wikipedia.org/wiki/Dominanta_(statystyka))**,
* **[mediana](https://pl.wikipedia.org/wiki/Mediana)**,
* **minimum** - wartość [minimalna](https://pl.wikipedia.org/wiki/Funkcje_minimum_i_maksimum) wraz z czasem,
* **maximum** - wartość [maksymalna](https://pl.wikipedia.org/wiki/Funkcje_minimum_i_maksimum) wraz z czasem,

## Working
Klawisz **Working** pozwala wyświetlić statystykę monitorowanej przez czujnik pracy urządzenia. Praca określana jest poprzez przekroczenie **work limitu** ustawionego na sensorze w zakładce **alarmy**. Użycie opcji Working oblicza:
* **work** - określenie sumarycznego czasu pracy monitorowanego urządzenia (**time**) oraz ilości cykli pracy (**count**),
* **idle** - określenie sumarycznego czasu bezczynności monitorowanego urządzenia (**time**) oraz ilości cykli bezczynności (**count**).