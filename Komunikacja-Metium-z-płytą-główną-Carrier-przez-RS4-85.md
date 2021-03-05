W celu komunikacji systemu Metium z płytą główną urządzenia chłodniczego firmy Carrier niezbędna jest konfiguracja odbywająca się w następujących krokach:

1. W Metium w opcji **Administracja-konfiguracja** należy ustawić w polu **version: professional** , zapisać zmiany i wykonać sugerowany restart.
2. Przejść do modułu **Wave** - będzie widoczna opcja **RS485** na górnej belce programu.
3. W katalogu głównym programu w pliku **dane.dat** należy umieścić wybraną daną systemu:
* **Windows**

> `portCCN=0` -> mock

> `portCCN=n` -> numer com=n

* **Linux+RPI**

> `portCCN=0` -> rs485

> `portCCN=n` -> rs485

> `portCCN=n` -> numer com=n