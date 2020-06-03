Opcja daje możliwość wygenerowania wydruku zestawienia danych oraz wygenerowania dokumentu csv, który może zostać wyeksportowany na zewnątrz programu Metium 

## Kartoteka
pozwala na wyświetlenie zestawienia z przeliczeniem wartości na: amplitude, RMS, energię FFT, wartość pierwszej i drugiej częstotliwości, training i kurtozę. Wcześniej należy zdefiniować za jaki okres i czujnik ma zostać wygenerowane zestawienie.

 * **[v] filtr trained** - zaznaczenie powoduje, że na zestawieniu pojawią się tylko pozycje, dla których wartość w polu trainig jest <> 0,

## Csv report
Pozwala na wygenerowanie dokumentu zapisanego w formacie csv zawierającego informacje takie jak: time,training,step,status,factor,date. Wygenerowanie opiera się na określeniu:

  * **zakres czasu** (ważne jest określenie niezbędnego okresu z dokładnością do minut, w celu ograniczenia ilości zapisów do analizy i wielkości pliku)
  * **line**, czyli wskazanie, której linii pomiarowej ma dotyczyć zestawienie (do wyboru jest line1, line2 i line3)
  * **filtr**:
     * all
     * training
     * shock
     * morse
     * stabilise
  * **format**
     * raw 1024 - zapisywane są faktyczne liczby z odczytów, odpowiednio w kolumnach C_1 ... C_1024 
     * FFT 512
     * raw slice 128
     * FFT slice 64
     * FFT quard 256
     * image 8*256
  * **Augm**
     * raw
     * offset*2
  * **Limit**


**Format:**
 1. **[pusty]** - generowane jest standardowe zestawienie wyświetlane w programie z możliwością zapisu w formacie PDF
 1. **csv** - generowane jest zestawienie w formacie csv (umożliwia wykonanie eksportu na zewnątrz z programu Metium)
 1. **audio** - generowane jest zestawienie audio 

**Ważne!!!**

Plik należy generować tylko za badany okres,tzn. w taki sposób, aby plik po wygenerowaniu nie był większy niż 30MB dla Metium na Raspberry oraz 300MB dla Metium w wersji Windows. Zalecanym edytorem do podlądu/edycji zawartości jest Notepad++.



Powrót do [Storage Wave](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec))
