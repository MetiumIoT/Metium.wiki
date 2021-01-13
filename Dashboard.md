[Discreet <<](https://github.com/MetiumIoT/Metium/wiki/Discreet-module/)

Moduł Dashboard pozwala na monitorowanie bieżących odczytów urządzeń pomiarowych. Przekazane dane są prezentowane w postaci wartości liczbowych oraz, po kliknięciu w opcję Graph, jako diagramy. Dzięki takiemu rozwiązaniu użytkownik ma możliwość dostrzec czy dany pomiar mieści się w określonym przedziale.

Dashboard pozwala na szybkie podjęcie działań, aby zapobiec na przykład uszkodzenia sprzętu na linii produkcyjnej, gdy temperatura urządzenia, powietrza lub cieczy znajduje się poza zakresem czyli jest zbyt wysoka lub zbyt niska.

Chart składa się z **"kafelek"** , która każda z nich odpowiada każdemu urządzeniu dodanemu do programu. Kafelka składa się z dwóch części:
* **Nagłówek** - zawiera informacje tj. nazwa urządzenia, stanowisko, adres MAC oraz ikonę,
* **Sekcja wartości** - składająca się z dwóch zakładek:
1. **Value** - wyświetlane są ostania wartość pomiarów urządzenia oraz rodzaj jej jednostka, napięcie źródła zasilania, dokładną godzinę ostatniego pomiaru.
2. **Graph** - wyświetlany jest graficzny wskaźnik wartości z określonym zakresem wartości minimalnej i maksymalnej. Możliwy jest wybór typu wskaźnika poprzez wybranie opcji **sensor -> edycja -> value3 -> chart**. Dostępne wskaźniki:
* **gauge** - wskaźnik półokrągły,
* **meter** - wskaźnik paskowy.