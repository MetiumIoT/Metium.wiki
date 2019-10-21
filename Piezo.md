# Czujniki piezo
[Testowany czujnik](https://rozh.en.alibaba.com/product/60749488146-218972394/100_mV_g_Standard_Size_Industrial_Vibration_and_Temperature_Accelerometers_RH103T.html?spm=a2700.icbuShop.41413.28.20c66aa5prEEVb)
## Działanie czujnika
Najprawdopodobniej jest to czujnik typu [IEPE](https://en.wikipedia.org/wiki/Integrated_Electronics_Piezo-Electric) z niskoimpedancyjnym wyjściem. Czujnik należy podłączyć do źródła prądowego a następnie mierzyć na nim napiecie. Z jakiegoś powodu sugeruje się wykorzystywanie kabli koncentrycznych.
### Parametry
* prąd zasilania 4mA (wartość z Ali, również wartość standardowa dla większości takich układów)
* Napiecie 24V (rekomendowana z Ali, również wartość standardowa)
### Schemat
![](https://upload.wikimedia.org/wikipedia/commons/b/bd/Iepe_principle.png)
## Testy do przeprowadzenia
* Stworzenie źródła prądowego 4mA zasilanego z 24V
* sprawdzenie zmiany napięcia na czujniku przy pomocy oscyloskopu, płytki 3ch lub płytki REF1 (może być wymagane jakieś zabezpieczenie/tłumienie sygnału, ponieważ będzie on w zagresie 0-24V i 12VDC przy bragu drgań).
![Co robi to pole?](https://upload.wikimedia.org/wikipedia/commons/d/d0/IEPE_bias_voltage.png)
### Możliwości budowy źródła
* Wykorzystanie [gotowego źródła](https://pl.mouser.com/ProductDetail/Nexperia/PSSI2021SAY115?qs=LOCUfHb8d9uGmlRc%2FuHP%2FA%3D%3D) o podjeżanych parametrach.
* OpAmp
* OpAmp+tranzystor

![](http://www.learningaboutelectronics.com/images/Current-source-circuit.png)
* tranzystor+elementy pasywne+ew diody

Najwięcej przykładów isnieje opartych o wzmacniacz+tranzystor, jednak proste układy tego typu podobno potrafią się wzbudać przy obciążeniu o dużej indukcyjności. Podobne do wzbudzenia problemy mogą potencjalnie wystąpić gdy obciążeniem będzie IEPE.
