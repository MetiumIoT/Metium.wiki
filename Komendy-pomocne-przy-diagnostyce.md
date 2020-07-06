Lista komend potrzebnych przy prowadzeniu diagnostyki w celu wykrycia problemów/awarii:

* `ps -axu `- lista uruchomionych procesów
* `ifconfig` - sprawdzenie statusu połącznia sieciowego (adres IP, MAC; rodzaj połączenia: eth lub wifi)
* `/opt/vc/bin/vcgencmd measure_temp` -sprawdzienie temperatury
* `kill -9 <nr_pid>` - zatrzymanie procesu z listy ps -axu
