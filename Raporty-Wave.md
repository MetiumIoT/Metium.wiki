opcja w [Storage Wave](https://github.com/MetiumIoT/Metium/wiki/Storage-Wave-(database-mrec))

Opcja daje możliwość wygenerowania wydruku zestawienia danych oraz wygenerowania dokumentu csv, który może zostać wyeksportowany na zewnątrz programu Metium 

## Kartoteka
pozwala na wyświetlenie zestawienia z przeliczeniem wartości na: amplitude, RMS, energię FFT, wartość pierwszej i drugiej częstotliwości, training i kurtozę. Wcześniej należy zdefiniować za jaki okres i czujnik ma zostać wygenerowane zestawienie.

 * **format** określenie formy rezultatu, dostępne 
 1. **[pusty]** - generowane jest standardowe zestawienie wyświetlane w programie z możliwością zapisu w formacie PDF
 1. **csv** - generowane jest zestawienie w formacie csv (umożliwia wykonanie eksportu na zewnątrz z programu)
 1. **audio** - generowane jest  format dla `audacity`, czyli jedna kolumna z wartościami
 * **[v] filtr trained** - zaznaczenie powoduje, że na zestawieniu pojawią się tylko pozycje, dla których wartość w polu `training` jest <> 0,
 * **line**, czyli wskazanie, której linii pomiarowej ma dotyczyć zestawienie (do wyboru jest line1, line2 i line3)
 * **limit** określenie wartości poniżej której rekordy są pomijane, limity dotyczą wartości w polach `max-min` i `RMS`
 * *[ ] checkboxy - określenie kolumn, które będą drukowane

## Csv report
Pozwala na wygenerowanie dokumentu zapisanego w formacie csv zawierającego informacje takie jak: `time,training,step,status,factor,date`. Wygenerowanie opiera się na określeniu:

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
     * map 64
     * ADMF 64
     * map + ADMF 128
  * **Category**
     * Origin
     * slice
     * Shift
     * shhift full
     * double
  * **Internal step**
     * step 16 rows 16 (256ms)
     * step 32 rows 16 (512ms)
     * step 64 rows 16 (1024ms)
     * step 16 rows 32 (512ms)
     * step 32 rows 32 (1000ms)
     * step 64 rows 32 (2000ms)
     * step 16 rows 64 (1000ms)
     * step 32 rows 64 (2000ms)
     * step 64 rows 64 (4000ms)
  * **Computing**
     * Amplitude - (dla opcji FFT) skala jest znormalizowana do amplitud częstotliwości
     * Energy - (dla opcji FFT) skala jest znormalizowana do energii częstotliwości
     * Mel - (dla opcji FFT)określającej subiektywny odbiór poziomu dźwięku przez ucho ludzkie względem obiektywnej skali
  * **Augmentation**
     * none
     * offset*2
     * offset*4
     * 9 shift
  * **Line**
     * line 1
     * line 2
     * line 3
  * **Selection**
     * all
     * from training
     * non quiet
  * **Limit**



**Ważne!!!**

Plik należy generować tylko za badany okres,tzn. w taki sposób, aby plik po wygenerowaniu nie był większy niż 30MB dla Metium na Raspberry oraz 300MB dla Metium w wersji Windows. Zalecanym edytorem do podglądu/edycji zawartości jest `Notepad++`.




