[storage <<](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec))


wave module-storage-scheduler

Opcja **scheduler** umożliwia stworzenie listy generatorów o zdefiniowanych parametrach. Scheduler ułatwia generowanie plików CSV, ponieważ z zapisanych wcześniej rekordów wybieramy nas interesujący i za pomocą **wykonaj** generujemy plik csv.

## Definicja
Dodanie nowego raportu następuje poprzez działanie **akcja-dopisz**.

### Ustalenie rodzaju i parametrów stałych
* **nazwa** - nazwa raportu
* **polecenie** - rodzaj raportu 
     - `[wave report csv]` - odpowiada raportowi storage - raporty - csv report
* **[parametry]** - okienko do definiowania parametrów stałych raportu

### Ustalanie sposobu dostarczenia 
- **[v] jako załącznik** - będzie generowany raport w postaci osobnego pliku nazwie wpisanej w pole **nazwa pliku**.
- **[v] download** - plik będzie pobierany po wykonaniu raportu

### Parametry zmienne
- **okres** 
    - `[stały]` - podany w parametrach lub "na żądnie"
- **formuła** - częstotliwość wysyłki
    - `[jednorazowo]` - wykonywany na żądanie, za pomocą funkcji **wykonaj** 

