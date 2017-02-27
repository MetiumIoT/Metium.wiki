
# Metium


Płyta czołowa jest modułem, gdzie wyświetlana jest lista czujników. Zawiera informacje tj.:
1. Status w postaci symbolu- zielony - aktywny / czerwony - nieaktywny 
2. Nazwa urządzenia 
3. Wartość (Value) - wartość pomiaru (podawana w jednostkach odpowiednich dla urządzenia np temperatura, wilgotność itd. )
4. Napięcie (VCC) - pojawia się po kliknięciu w nagłówek Value - wartości napięcia źródeł zasilania
5. Wykresy - wyświetlane są na podstawie danych pochodzących z ostatniej doby.

W prawym górnym rogu znajduje się przycisk, którego naciśniecie powoduje pojawienie się Menu głównego. W Menu tym znajduje się możliwość przejscia do poszczególnych modułów tj.:

1. Spot - lista urządzeń - w tym miejscu można prowadzić edycję urządzeń (zmiana nazwy, określenie położenia, zakresu pomiarów itp.),
2. Dashboard - interfejs użytkownika - użytkownik ma możliwość podglądu bierzącego odczytu przedstawione w formie liczbowej lub graficznej,
3. Database - baza danych - podgląd danych, generowanie wykresy,
4. Chart - możliwa jest tu wygenerowanie wykresu
5. Server - informacje techniczne związane z połączeniem urządzeń z serwerem,
6. Administration - administracja programem,
7. Logout - wylogowanie się z programu.

# Dashboard

Moduł Dashboard pozwala na monitorowanie bieżących odczytów urządzeń pomiarowych. Przekazane dane są prezentowane nie tylko w postaci zwykłych liczb, a po kliknięciu w opcję Graph również jako diagramy, które są wygodnym rozwiązaniem dla wzrokowców. Dzięki takiemu rozwiązaniu użytkownik ma możliwość dostrzec czy dany pomiar mieści się w określonym przedziale.

Dashboard pozwala na szybkie podjęcie działań, aby zapobiec na przykład uszkodzenia sprzętu na linii produkcyjnej, gdy temperatura urządzenia, powietrza lub cieczy znajduje się poza zakresami diagramów czyli jest zbyt wysoka lub zbyt niska.

# Database

Database jest modułem, który zawiera wszystkie zapisy danych przesyłanych przez urządzenia. Module tym jest możliwość wygenerowania wydruku zestawienia okresowego, błędów i serwisowego. Aby przejść do podglądu wybranego zestawienia należy wybrać opcję zestawienia i wybrać okresowy , błędów lub serwisowy. Generowanie wykresu z tej części programu należy wybrać wykres -> dane. W opcji setup możliwe jest skonfigurowanie urządzenia.

# Server

Zakładka Serwer pochodząca z programu IRS Madar.  W oknie znajduje się lista urządzeń, które są połączone z serwerem. Dane przechowywane w tabeli dotyczą parametrów związanych ze stanem połączenia. W tabeli znajdują się kolumny:

Spot - znajduje się tu nazwa nadana urządzeniu,
Connection - informuje o statusie podłączenia urządzenia,
RSSI - zawiera informacje na temat zasięgu odbieranego przez serwer,
Last time - godzina ostatniego pomiaru,
Call - ilość wysłanych danych,
MAC - zawiera adres MAC urządzenia,
VCC - posiada dane na temat napięcia baterii urządzenia
Frame - zawiera adres bramki, przez którą łączy się urządzenie,
Device - zawiera nazwę modelu urządzenia pomiarowego.

Wybierając urządzenie z listy, wyświetlane są informacje w małym okienku. Znajdują się tu szczegółowe informacje o czujniku: 

Logon - godzina ostatniego logowania, 
Disconnect - godzina ostatniego przerwanego połączenia, 
Messages - liczba otrzymanych/nieotrzymanych wiadomości, 
Adress - adres połączenia urządzenia z serwerem,
Version - wersja oprogramowania urządzania,
Address HOP - adres  w przypadku, gdy czujnik nie tylko wysyła swoje informacje, ale również jest pośrednikiem w przesyłaniu informacji od innych urządzeń,
Mode - interwał przesyłania danych.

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

# Czujniki

Urządzenie wykorzystywane do pomiarów temperatury to cyfrowy czujnik temperatury DS18B20. Napięcie niezbędne do działania urządzenia to 3,0 - 5,5V. Zakres pomiarów jakie może wykonywać te urządzenie mieści się w przedziale od -55 st.C do 125 st.C, natomiast w zakresie od -10 st.C do 85 st.C dokładność pomiarowa wynosi ok. 0,5 st.C. Czujnik posiada wodoszczelną obudowę.

Urządzeniem pozwalającym wykonać pomiar temperatury jest moduł MAX6675. Jego główną zaletą jest to, że umożliwia zmierzyć wysoką temperaturę. Zakres pomiarowy tego urządzenia mieści się od 0 st.C do 1024 st.C . Ważnym elementem tego układu jest również termopara, która bezpośrednio mierzy temperaturę i przekazuje informację dalej do urządzenia. Napięcie wymagane do zasilania to 5V.

Urządzenie YL-69. Zestaw składający się z modułu głównego, sondy pomiarowej oraz z kilku przewodów łączących wszystkie elementy w całość, pozwala zmierzyć poziom wilgotności gruntu. Należy umieścić sondę w glebie, dalej informacje biegną od sondy przez moduł aż do bazy. Urządzenie przekazuje informacje o wysokim lub niskim stanie wilgoci. Typ zasilania 3,3-5V.

Urządzenie GY-271. Czujnik do pomiaru pola magnetycznego w trzech osiach. Charakteryzuje się niewielkimi rozmiarami, niskim poborem prądu oraz prostą obsługą. Komunikuje się poprzez magistralę I2C. Dzięki wbudowanym regulatorom pracuje z napięciami zarówno 3,3 V jak i 5 V.
Specyfikacja
Napięcie zasilania: od 3,3 V do 5,0 V
Napięcie pracy wyprowadzeń: od 3,3 V do 5,0 V
Pobór prądu:  do 1000 uA
Trzy osie: X, Y, Z
Interfejs komunikacyjny: I2C (TWI)
Wbudowane rezystory 2,2 k? podciągające linie SDA i SCL
Rozdzielczość: 12 bitów dla każdej osi - 2 mili gaus
Zakres pomiarowe (konfigurowalne): ±8 gaus

Urządzenie  ASC 712 Moduł czujnika natężenia prądu 0 - 30A  wykorzystujący do pomiaru efekt halla.
Właściwości:
Pomiar natężenia prądu: 0-30A.
Czułość: 185 mV/A.
Zasilanie: 5V.
Wyjście: analogowe.
Wymiary: 31x13x12mm


# Anteny

Istotnym elementem jest łączność pomiędzy czujnikami a bazą, która otrzymuje informacje. Zbierane dane przesyłane są drogą bezprzewodową, więc  sygnał pomiędzy urządzeniami musi być trwały. W celu zachowania odpowiedniej łączności wymagane jest zastosowanie anten. Urządzenie bez jakiejkolwiek anteny jest narażone na częste przerwy w sygnale na niewielkiej odległości. 

Zastosowanie anteny zwiększa trwałość sygnału, przez co urządzenie może znajdować się w większej odległości od bazy nie tracąc w diametralny sposób sygnału.

W programie IRS Madar siła sygnału jest monitorowana i istnieje możliwość sprawdzenia jakość sygnału dla określonego urządzenia. W module Server jest tabela, w której w kolumnie RSSI znajduje się informacja o sile sygnału podawana w decybelometrach (dBm).

Rodzaje anten:
- czipowa -utrzymuje sygnał na dużych odległościach, jednak w przypadku przeszkód tj. grubsza ściana lub strop sygnał jest zakłócany,
- płytkowa - skutecznie utrzymuje siłę sygnału,  pomimo przeszkód i dużej odległości utrzymuje łączność,
- pionowa - popularna w urządzeniach WiFi, skuteczność porównywalna jak dla anteny płytkowej,
- z drutu - antena o prostej budowie i niższej skuteczność ,
- brak anteny w urządzeniu pomiarowym ogranicza jego pracę do krótkich odległości oraz obszaru o znikomym występowaniu przeszkód i zakłóceń.



