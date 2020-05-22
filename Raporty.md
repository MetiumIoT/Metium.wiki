Opcja daje możliwość wygenerowania wydruku zestawienia okresowego, błędów i serwisowego. Aby przejść do podglądu wybranego zestawienia należy wybrać opcję zestawienia i wybrać okresowy, błędów lub serwisowy. 

* **kartoteka**: pozwala na wyświetlenie zestawienia z przeliczeniem wartości na: amplitude, RMS, energię FFT, wartość pierwszej i drugiej częstotliwości, training i kurtozę. Wcześniej należy zdefiniować za jaki okres i czujnik ma zostać wygenerowane zestawienie.

wydruk danych: zaznaczyć SEQ, program podaje zgubione LOST. Ostani numer lp. określa liczbę message

* **csv report**: pozwala na wygenerowanie dokumentu zapisanego w formacie csv zawierającego informacje takie jak: time,training,step,status,factor,date. Wygenerowanie opiera się na określeniu:

  * **zakres czasu** (ważne jest określenie niezbędnego okresu z dokładnością do minut, w celu ograniczenia zbędnej wielkości pliku)
  * **line**, czyli wskazanie, której linii pomiarowej ma dotyczyć zestawienie (do wyboru jest line1, line2 i line3)
  * **filtr**:
     * all
     * training
     * shock
     * morse
     * stabilise
  * **format**
     * raw 1024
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

* **serwisowy**:  podsumowanie liczby ramek, + filtrowanie rodzaju
