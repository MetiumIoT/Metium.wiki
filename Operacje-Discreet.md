W module **Discreet - Storage** w górnym menu znajduje się lista opcji **operacje** gdzie dostępne są:
* **[computer](https://github.com/MetiumIoT/Metium/wiki/Computer-Discreet)** - opcja umożliwia wykonanie szeregu obliczeń na pomiarach z wybranego sensora, z określonego przedziału czasu. Możliwe jest przykładowo uzyskanie różnych danych statystycznych jak maksymalnej i minimalnej wartości odczytu, średniej arytmetycznej, wariancji, współczynników korelacji liniowej Pearsona itp. `[link](link)`,
* **konfiguracja** - wejście do konfiguracji Metium,
* **repair data** - opcja służąca do naprawy danych - przed skorzystaniem z opcji należy wybrać konkretny sensor oraz konkretny dzień, z którego dane mają zostać naprawione,
* **JSON data**
* **CSV data**
* **CSV data reshape**
* **CSV update** - modyfikacja danych w bazie na podstawie pliku, na przekład wartości account. 

Plik tekstowy, przykładowa postać:
```
time,training,description,account1
1618700414000,20,00:00:14.000,3
1618700415000,20,00:00:15.000,3
1618700416000,20,00:00:16.000,2
```

* **JSON Slice**
* **CSV Slice**
* **CSV image**
* **download zip** - pobranie bazy danych z wybranego (wyświetlonego) na liście dnia.
