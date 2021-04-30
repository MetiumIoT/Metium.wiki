[Discreet <<](https://github.com/MetiumIoT/Metium/wiki/Discreet-module/)

**Connection** jest modułem, gdzie wyświetlana jest lista czujników. Zawiera informacje tj.:
1. **Status w postaci symbolu** - zielony - aktywny / czerwony - nieaktywny 
2. **Nazwa urządzenia** 
3. **Wartość** (Value, Value 2) - wartość pomiaru (podawana w jednostkach odpowiednich dla urządzenia np temperatura, wilgotność, amplituda i częstotliwość drgań itd.)
4. **Napięcie** (VCC) - pojawia się po kliknięciu w nagłówek Value - wartości napięcia źródeł zasilania
5. **Wykresy** - wyświetlane są na podstawie zapisanych danych, 
    - kliknięcie na nagłówku kolumny nad wykresem przełączania zakres czasowy (z ostatniej doby, z dwóch dni, z miesiąca)
    - kliknięcie w nagłwek kolumn Value - zmienia wartości wyświetlane na wykresie (v1 lub v2)

Po kliknięciu w wybraną pozycję na liście czujników wyświetlona zostaje okno opisu z podstawowymi informacjami tj.:
* **MAC** - adres MAC urządzenia,
* **ADDR** - adres nadany urządzeniu przez program,
* **VCC** - napięcie źródła zasilania,
* **RSSI** - siła sygnału.

Kliknięcie małej ikony w oknie opisu powoduje wygenerowanie wykresu dla wybranego czujnika.
