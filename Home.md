
# Metium


Płyta czołowa jest modułem, gdzie wyświetlana jest lista czujników. Zawiera informacje tj.:
1. Status w postaci symbolu- zielony - aktywny / czerwony - nieaktywny 
2. Nazwa urządzenia 
3. Wartość (Value) - wartość pomiaru (podawana w jednostkach odpowiednich dla urządzenia np temperatura, wilgotność itd. )
4. Napięcie (VCC) - pojawia się po kliknięciu w nagłówek Value - wartości napięcia źródeł zasilania
5. Wykresy - wyświetlane są na podstawie danych pochodzących z ostatniej doby.

W prawym górnym rogu znajduje się przycisk, którego naciśniecie powoduje pojawienie się Menu głównego. W Menu tym znajduje się możliwość przejscia do poszczególnych modułów tj.:

1. [Spot](https://github.com/MetiumIoT/Metium/wiki/Spot) - lista urządzeń - w tym miejscu można prowadzić edycję urządzeń (zmiana nazwy, określenie położenia, zakresu pomiarów itp.),
2. [Dashboard](https://github.com/MetiumIoT/Metium/wiki/Dashboard) - interfejs użytkownika - użytkownik ma możliwość podglądu bierzącego odczytu przedstawione w formie liczbowej lub graficznej,
3. [Database](https://github.com/MetiumIoT/Metium/wiki/Database) - baza danych - podgląd danych, generowanie wykresy,
4. [Chart](https://github.com/MetiumIoT/Metium/wiki/Chart) - możliwa jest tu wygenerowanie wykresu
5. [Server](https://github.com/MetiumIoT/Metium/wiki/Server) - informacje techniczne związane z połączeniem urządzeń z serwerem,
6. Administration - administracja programem,
7. Logout - wylogowanie się z programu.

# Tworzenie wykresów:

database -> wykres -> dane

Należy wybrać:
1. zakres czasu from (od) till (do),
2. odstępy czasu (raster),
3. czujnik/czujniki,
4. wartości, na podstawie których ma zostać wygenerowany wykres ( V3 )

Określanie zakresów wykresów/diagramów (dotyczy płyty czołowej i dashboardu)

Spot -> ( należy wybrać czujnik ) -> edycja -> value3 -> min max

Po ustaleniu zakresu wykresy/diagramy będą wyświetlały dane w ustawionych przedziałach.

