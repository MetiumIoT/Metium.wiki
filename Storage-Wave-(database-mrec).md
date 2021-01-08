Storage jest modułem, który zawiera wszystkie zapisy danych przesyłanych przez urządzenie.
W storage pod edycją pozycji powinny być wypełnione pola **sensor** oraz **gatunek** wartościami. W przypadku braku taki zapis należy uzupełnić w pierwszej pozycji dnia i posłużyć się opcją w **Storage operacje-repair data** , gdzie zostaną uzupełnione wartościami pola **sensor** i **gatunek** . Następne dane zapisywane po naprawie danych będą zawierały te wartości według schematu wcześniejszych danych.


Generowanie wykresu z tej części programu należy wybrać **wykres -> dane**. 

W opcji setup możliwe jest skonfigurowanie urządzenia.


### Wyświetlanie wyselekcjonowanych zapisów

W module Storage istnieje możliwość wyświetlenia tylko wyselekcjonowanych zapisów poprzez wybranie w filtrze (filtr znajduje się w dolnej części okna poniżej listy zapisów w bazie ) opcji:
1. **line1**- dane tylko z jednej linii geofonu
1. **line2**- dane tylko z drugiej linii geofonu
1. **line3** - dane tylko z trzeciej linii geofonu
1. **training** - dane oznaczone jako training
1. **fir50** - dane nie zawierające przydźwięku wynikającego z zasilania AC (50Hz)
1. **control** - dane serwisowe (knock, status, hello) informujące o stanie urządzenia.

### Download zip

Opcja **operacje - download zip** umożliwia na wygenerowanie i pobranie archiwum zapisanego w formacie **.zip** . Po rozpakowaniu pliku do katalogu istnieje możliwość uruchomienia programu w wersji desktopowej na tych danych w celu analizy zebranych przez urządzenie informacji. **Download zip generowane jest z jednego dnia, aktualnie wyświetlanego w Storage.**


### Repair data
Narzędzie repair data dostępne pod opcją **operacje**.
Zadaniem tego narzędzia jest wprowadzenie zmian/naprawa danych.
Repair data należy użyć w przypadku:
* wprowadzenia zmian w jednym rekordzie w **edycji** np. uzupełnienie pól gatunek i sensor
* w **edycji** sensora, gdzie wprowadzone zostały zmiany np. w **account** w zakładce **alarmy**


### Akcja
Narzędzie **Akcja** pozwala na zarządzanie danymi w bazie danych. Zarządzanie odbywa się przy wykorzystaniu opcji:
* **dopisywanie F2** - umożliwia utworzenie na nowo rekordu w bazie
* **duplikowanie Ctrl F2** - umożliwia na skopiowanie/+edycję zaznaczonego rekordu
* **szukanie F7** - otwiera okno z polem wyszukiwania
* **kasowanie** - usuwa trwale zaznaczony rekord w bazie

Przy używaniu opcji **dopisywanie** oraz **duplikowanie**, należy pamiętać, iż zapisane rekordy w bazie są widoczne na końcu listy w **Storage**. Aby dopisane rekordy były wyświetlone w bazie chronologicznie, należy wykonać **sortowanie** poprzez wybranie klawisza **F6**.

### Chart
* value
* triple
* spectrum
* spectrum slice
* species
* frequences

### Raporty 
* kartoteka
* csv report

### Operacje
* [download zip](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec)#download-zip)
* repair data
* repair measure

### Import
* csv update
* label update
* audio import
* shift update
* mock pipe edit

### Neutrale
* flask store data
* flask retrieve results
* start Keras model
* send slide FFT to predikt
* send slide raw to predikt
* send all FFT do predikt
* sed all raw to predikt

### Scheduler










### Plik
mrecRRRRMMDD.dat na przykład mrec20200619.dat