
# Metium

## Program IRS 
Pojawia się [Płyta czołowa](https://github.com/MetiumIoT/Metium/wiki/Plyta_czolowa)
Płyta czołowa jest modułem, gdzie wyświetlana jest lista czujników. Zawiera informacje tj.:
1. **Status w postaci symbolu** - zielony - aktywny / czerwony - nieaktywny 
2. **Nazwa urządzenia** 
3. **Wartość** (Value) - wartość pomiaru (podawana w jednostkach odpowiednich dla urządzenia np temperatura, wilgotność itd. )
4. **Napięcie** (VCC) - pojawia się po kliknięciu w nagłówek Value - wartości napięcia źródeł zasilania
5. **Wykresy** - wyświetlane są na podstawie danych pochodzących z ostatniej doby.

Po kliknięciu w wybraną pozycję na liście czujników wyświetlona zostaje okno opisu z podstawowymi informacjami tj.:
* **MAC** - adres MAC urządzenia,
* **ADDR** - adres nadany urządzeniu przez program,
* **VCC** - napięcie źródła zasilania,
* **RSSI** - siła sygnału.

Kliknięcie małej ikony w oknie opisu powoduje wygenerowanie wykresu dla wybranego czujnika.

W prawym górnym rogu znajduje się przycisk, którego naciśniecie powoduje pojawienie się Menu głównego. W Menu tym znajduje się możliwość przejścia do poszczególnych modułów tj.:

1. [Spot](https://github.com/MetiumIoT/Metium/wiki/Spot) - lista urządzeń - w tym miejscu można prowadzić edycję urządzeń (zmiana nazwy, określenie położenia, zakresu pomiarów itp.),
2. [Dashboard](https://github.com/MetiumIoT/Metium/wiki/Dashboard) - interfejs użytkownika - użytkownik ma możliwość podglądu bierzącego odczytu przedstawione w formie liczbowej lub graficznej,
3. [Database](https://github.com/MetiumIoT/Metium/wiki/Database) - baza danych - podgląd danych, generowanie wykresy,
4. [Chart](https://github.com/MetiumIoT/Metium/wiki/Chart) - możliwa jest tu wygenerowanie wykresu
5. [Server](https://github.com/MetiumIoT/Metium/wiki/Server) - informacje techniczne związane z połączeniem urządzeń z serwerem,
6. [Administration](https://github.com/MetiumIoT/Metium/wiki/Administration) - administracja programem,
7. **Logout** - wylogowanie się z programu.

### Instrukcje konfiguracyjne
* [Jak wyświetlić pomiary na swojej stronie internetowej?](Wyświetlanie-pomiarów-na-stronie-internetowej)