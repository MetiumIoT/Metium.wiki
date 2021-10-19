[Discreet <<](https://github.com/MetiumIoT/Metium/wiki/Discreet-module/)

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
2) rozwiązania lighthouse i watchdog - [Monitoring stanu serwerów](https://github.com/MetiumIoT/Metium/wiki/Monitoring-stanu-serwer%C3%B3w)
3) Gatunek: neurale - pozwala na rejestrację zapisów predykji z ML

### Zakładka alarmy
#### Blok pól związanych z ustawieniem parametrów monitorowanej pracy oczujnikowanego urządzenia
Ustawienia w tej zakładce pozwalają skonfigurować rodzaj oraz wartości z zakresu wykresu 
W programie możliwa jest konfiguracja danych w postaci dwóch banków **value1** i **value2**
* **value** - rodzaj wartości której dotyczą wskazane limity,
* **Minimum** - wartość minimalna zakresu pomiarowego,
* **Optimum low** - optymalnie minimalna wartość zakresu pomiarowego,
* **Work limit** - ustalenie wartości wskazującej na wykonywaną pracę
* **Optimum high** - optymalnie maksymalna wartość zakresu pomiarowego,
* **Maximum** - wartość maksymalna zakresu pomiarowego.
* **Histeresis** - wartość przesunięcia dla przekroczenia maximum dla tendencji rosnącej (początek alarmu) i malejącej (wskazanie końca alarmu)

#### Blok pól związanych zarejestrowaną pracą oczujnikowanego urządzenia
* **Factor** - parametr przeliczający określone wartości do porządanego rzędu wielkości.
* **Working Count** - liczba cykli rozpoznanej pracy oczujnikowanego urządzenia liczona jako ilość przekroczeń wartości podanej w polu **Work limit*,* z tolerancją wartości podanej w polu **Histeresis**. Pole uzupełniane automatycznie.
* **Working collect time** - sumaryczny czas rozpoznanej pracy oczujnikowanego urządzenia liczony jako suma czasu przekroczeń wartości podanej w polu **Work limit*,* z tolerancją wartości podanej w polu **Histeresis**. Pole uzupełniane automatycznie.
* **collect period from** - data i godzina od której naliczane są wartości pól **Working Count** oraz **Working collect time**. Pole uzupełniane automatycznie.
* **collect period till** - data i godzina do której naliczane są wartości pól **Working Count** oraz **Working collect time**. Pole uzupełniane automatycznie.

#### Blok pól account służących do wyboru obliczanych i zapisywanych wartości wirtualnych
Pola **mode account 1**, **mode account 2**, **mode account 3** pozwalają na wybór funkcji według, której będzie obliczana wirtualna wartość dla każdego pomiaru (np. wybrana wartość statystyczna). Wartość ta jest następnie zapisywana w każdym rekordzie z pomiarem w analogicznym polu **account 1**, **account 2**, **account 3**.
Pola **mode account 1**, **mode account 2**, **mode account 3** pozwalają na wybór następujących funkcji (modeli matematycznych):
* **moving avr long** - [średnia krocząca](https://pl.wikipedia.org/wiki/%C5%9Arednia_ruchoma) długa,
* **difference long** - [indeks łańcuchowy](https://pl.wikipedia.org/wiki/Indeks_%C5%82a%C5%84cuchowy),
* **time of rise** - informacja od ilu pomiarów wartość pomiaru rośnie,
* **rise avr** - time of rise na średniej kroczącej,
* **moving avr short** - [średnia krocząca](https://pl.wikipedia.org/wiki/%C5%9Arednia_ruchoma) krótka,
* **collect hour** -
* **time rest** - czas jaki upłynął od ostatniej zakończonej pracy monitorowanego urządzenia (Czas ten liczony jest od ostatniego rekordu oznaczonego jako [V]working),
* **current energy quant** - energia prądu elektrycznego
* **current power** - moc prądu elektrycznego

Przy każdym polu **mode account** należy dodatkowo wybrać wartość, z której będzie liczona wartość wirtualna - należy wybrać jedną wartość z dostępnych **V1**, **V2**, **V3**, **V4**. 

Po uzupełnieniu pól należy zapisać wprowadzone dane przy użyciu przycisku zatwierdź. Nowe urządzenie pojawi się w programie w ciągu 15 minut.

### Zakładka łączność
#### Wysyłanie informacji dla konkretnego użytkownika
* **Operator** - wybór z listy operatorów
* **Value** - rodzaj wartości, której osiągnięcie spowoduje wysłanie informacji do wskazanego operatora
  * maximum
  * optimum max
  * optimum min
  * miniumum
  * break
  * disconnnect
* **Medium** - wybór sposobu otrzymywania przez operatora informacji (**email** lub **SMS**)
* **Delay** - określenie opóźnienia otrzymywania przez operatora informacji (1min do 60 min)
#### Połączenie czujnika z "chmurą" lub innym RPI

* **Host** - numer HOST urządzenia, z którym łączy się czujnik
* **Remote ID** - numer ID podany w polu ID z urządzenia, z którym łączy się czujnik
* **ID** - pole uzupełniane automatycznie - przypisanie numeru ID czujnikowi
* **Order**

#### Transmitowanie 

* **pośrednik** - ON/OFF - czujnik pracuje jako transmiter/wzmacniacz sygnału dla innego czujnika komunikującego się z jednostką centralną (w tym trybie czujnik pracuje w sposób ciągły co zwiększa zużycie energii)
* **sterowanie** - ON/OFF - czujnik pracuje jako urządzenie sterujące przetwarzając otrzymane sygnały na polecenie (w tym trybie czujnik pracuje w sposób ciągły co zwiększa zużycie energii)

### Zakładka historia

W tej zakładce są zapisywane chronologiczne treści umieszczane i zapisywane w polu **info** w zakładce **Dane**


### Wczytywanie zdjęcia 

Możliwe jest dodanie zdjęcia do wybranej pozycji z czujnikiem. Aby dodać zdjęcie należy zaznaczyć pozycję konkretnego sensora, wybrać opcję wczytaj zdjęcie , a następnie wybrać z dysku plik w formacie .jpg i kliknąć upload. Załadowane zdjęcie jest widoczne pod edycją sensora. Funkcjonalność ta pozwala na szybsze określenie lokalizacji czujnika wzorując się na zawartości widocznej na zdjęciu.




