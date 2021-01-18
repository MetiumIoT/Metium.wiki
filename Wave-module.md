[Home <<](https://github.com/MetiumIoT/Metium/wiki)

**Wave module** jest modułem, w którym rejestrowany jest sygnał falowy. Przykładem rejestracji takiego sygnału są odczyty z geofonu. 
Zobacz: [Użytkowanie Metium z geofonami](https://github.com/MetiumIoT/Metium/wiki/U%C5%BCytkowanie-dla-rejestracji-sygna%C5%82u-ci%C4%85g%C5%82ego-(geofony))

Wave module ma swoje odzwierciedlenie w bazie Discreet module gdzie znajdują się przetworzone (przeliczone) dane falowe.

### Moduły podrzędne
- [Monitor](https://github.com/MetiumIoT/Metium/wiki/Monitor)
- [Storage](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec))
- [Computer](https://github.com/MetiumIoT/Metium/wiki/Computer)
- [Chart](https://github.com/MetiumIoT/Metium/wiki/Chart-Wave)

### Oznaczanie treningów
Treningi prócz jednoznacznego określenia wartości danej sekundy (wpisanie wartości trening do rekordu) można oznaczać grupowo (`??1` - `??2` jako start stop zakresu) oraz dokładną pozycję krótkiego wydarzenia w dźwięku (wartość `phase` - czyli dokładna milisekunda oznaczająca start wydarzenia w danym rekordzie). Można oznaczyć do 2 wydarzeń w jednym rekordzie.

Wartość `phase` najłatwiej ustalić z poziomu oznaczania treningów na wykresie [chart-values](https://github.com/MetiumIoT/Metium/wiki/Chart---Value).

Trzecim miejscem do oznaczenie treningów jest **compyuter** w którym jak zaznaczymy rekordy np. **1d% noquite** i wybierzymy opcję `training` - baza treningów powinna się zaktualizować o te wartości