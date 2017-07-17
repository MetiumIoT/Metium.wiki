[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

# WebApi
## connection
 
request: 

    ``http://127.0.0.1:8001/json.htm?name=RPI;pass=6eaiLmzne6LMWNPY7YL66Q==;report=connection;``

response: 

```JSON
    {"time":1494761980401,"connection":[{"name":"","MAC":"00000000","addr":"","VCC":""},{"name":"hx711","MAC":"00190000","addr":"","VCC":""},{"name":"T - mmax zew","MAC":"00002200","addr":"","VCC":""},{"name":"T - mmax 2","MAC":"00210001","addr":"","VCC":""},{"name":"T - Biurko A1","MAC":"00170302","addr":"","VCC":""},{"name":"T - WC A5","MAC":"0017031F","addr":"","VCC":""},{"name":"T - temp A8","MAC":"00170383","addr":"","VCC":""},{"name":"T - Podloga A9","MAC":"001703FA","addr":"","VCC":""},{"name":"T - Okno u E_R temp2","MAC":"0017024C","addr":"","VCC":""},{"name":"T - Sufit A4","MAC":"00170485","addr":"","VCC":""},{"name":"K - mc6553","MAC":"00230000","addr":"","VCC":""},{"name":"test","MAC":"00130020","addr":"","VCC":""},{"name":"T - Zielona antena","MAC":"00170312","addr":"","VCC":""},{"name":"T - Antena WiFi","MAC":"001701ED","addr":"","VCC":""},{"name":"P - Monitor 1","MAC":"00220030","addr":"","VCC":""},{"name":"P - Komputer2","MAC":"00220031","addr":"","VCC":""},{"name":"K - Drzwi lazienki","MAC":"00230002","addr":"","VCC":""}]}
```
   
## measure

parameters:
* mac - MAC address
* fromtime - unix time msec
* tilltime - unix time msec
* raster  - step between value (1 - month, 2 - days, 3 - hour, 4 - min, 5 - sec)

## oscilloscope
  for fast changed signals (eq.heart preasure)
parameters:
* mac - MAC address
* fromtime - unix time msec
* tilltime - unix time msec

