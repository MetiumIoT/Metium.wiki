### Programowanie STM32 z RaspberryPi

[Podłączenie SWD do Raspberry](https://github.com/MetiumIoT/Metium/wiki/Po%C5%82%C4%85czenie-urz%C4%85dze%C5%84---pinout)

Przykład użycia (wgranie wsadu z pliku /root/test.elf)

`openocd -f min_openocd_config.cfg -f /root/test.elf`

lub

`openocd -f /root/openocd-code/min_openocd_config.cfg -c "program /root/test.elf" -c reset -c shutdown`

**Instalacja OpenOCD na RaspberryPi**

Uruchamiane jako root:
```
apt update
apt install git autoconf libtool make pkg-config libusb-1.0-0 libusb-1.0-0-dev telnet
git clone git://git.code.sf.net/p/openocd/code
cd openocd-code
./bootstrap
./configure --enable-sysfsgpio --enable-bcm2835gpio
make
make install
```

**Konfiguracja**

Plik /root/openocd-code/min_openocd_config.cfg
```
interface sysfsgpio

# minimal swd setup
sysfsgpio_swdio_num 24
sysfsgpio_swclk_num 25
sysfsgpio_srst_num 23

transport select swd

reset_config srst_only
reset_config srst_nogate
reset_config connect_assert_srst

source [find target/stm32f0x.cfg]

adapter_nsrst_delay 100
adapter_nsrst_assert_width 100

init
targets
reset halt
```

**Źródła**

[https://github.com/google/stm32_bare_lib](https://github.com/google/stm32_bare_lib)

