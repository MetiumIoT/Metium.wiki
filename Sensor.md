[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

Moduł **Sensor** to lista urządzeń, którymi można zarządzać. W tym miejscu można dodawać nowe urządzenia, edytować i usuwać wcześniej dodane. Możliwe jest przejście do modułu Storage poprzez opcję [pomiary](https://github.com/MetiumIoT/Metium/wiki/Storage-(database)).

Aby dodać nowe urządzenia należy poprzez wybranie opcji **dopisz** w dolnej części okna, co spowoduje wyświetlenie okna punkt. Kolejnym etapem dodawania urządzenia jest wypełnienie pól:
### Zakładka dane
* **Nazwa** - nazwa nadana urządzeniu,
* **Stanowisko** - (opcjonalnie) nazwa stanowiska, na którym będą prowadzone pomiary przez urządzenie,
* **Miejsce** - (opcjonalnie) nazwa miejsca, która pozwoli na zlokalizowanie urządzenia,
* **MAC** - (alfanumeryczny) adres urządzenia, który można odnaleźć w module Server ( nowo podłączone urządzenie w module Server posiada puste pole w kolumnie nazwa), jest niezbędny w dodawaniu nowego urządzenia w programie,
* **Gatunek** - model dodawanego urządzenia, dokonanie wyboru jest niezbędne do prawidłowego działania urządzenia z programem,
* **Interwał** - pozwala na określenie częstotliwości zapisów pomiarowych w bazie danych (domyślnie ustawiona wartość 3s),
* **Transmiter** - możliwość wykorzystania czujnika dodatkowo jako urządzenie transmitujące sygnał innego urządzenia,
* **Steering** - możliwość wykorzystania czujnika dodatkowo jako urządzenie sterujące sygnałem,

* **host** - CHMURA: numer serwera hosta, z którego są czytane sensory (jednostki centralnej) 1),
* **remote id** - CHMURA: numer id sensora na hoście, z którego są czytane sensory,

* **Rodzaj** - należy dokonać selekcji typu dodawanego urządzenia,
* **Icon** - (opcjonalnie) istnieje możliwość wybrania ikony dla danego urządzenia, która jest widoczna w module Dashboard,
* **Group** - (opcjonalnie) pozwala na przypisanie urządzenia do określonej grupy urządzeń pomiarowych,
* **Address** - adres nadawany przez program na daną sesję połączeniową, pozwala programowi zidentyfikować urządzenie oraz należące do niego dane.

UWAGI
1) powiązane z numerem wprowadzonym na host - w opcji **kofiguracja** pole: _host_

### Zakładka alarmy
Ustawienia w tej zakładce pozwalają skonfigurować rodzaj oraz wartości z zakresu wykresu 
W programie możliwa jest konfiguracja danych w postaci dwóch banków **value1** i **value3**
* **value** - rodzaj wartości której dotycza wskazane limity,
* **Minimum** - wartość minimalna zakresu pomiarowego,
* **Optimum low** - optymalnie minimalna wartość zakresu pomiarowego,
* **Work limit** - ustalenie wartości wskazującej na wykonywaną pracę
* **Optimum high** - optymalnie maksymalna wartość zakresu pomiarowego,
* **Maximum** - wartość maksymalna zakresu pomiarowego.
* **Histeresis** - wartość przesunięcia dla przekroczenia maximum dla tendencji rosnącej (początek alarmu) i malejącek (wskazanie końca alarmu)

Po uzupełnieniu pól należy zapisać wprowadzone dane przy użyciu przycisku zatwierdź. Nowe urządzenie pojawi się w programie w ciągu 15 minut.





