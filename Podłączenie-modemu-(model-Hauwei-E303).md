### Podłączenie modemu (model Hauwei E303)
Należy pobrać oprogramowanie:
* usb_modem
```
sudo apt-get install usb-modeswitch
```
* ppp
```
sudo apt-get install ppp
```
* UMTSKeeper
```
sudo mkdir umtskeeper
cd umtskeeper
sudo wget "http://zool33.uni-graz.at/petz/umtskeeper/src/umtskeeper.tar.gz"
sudo tar -xzvf umtskeeper.tar.gz
sudo chmod +x umtskeeper
```
* sakis3g (ta sama lokalizacja co umtskeeper)
```
sudo wget "http://downloads.sourceforge.net/project/vim-n4n0/sakis3g.tar.gz?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fvim-n4n0%2Ffiles%2F&ts=1363537696&use_mirror=tene~t" -O sakis3g.tar.gz
sudo tar -xzvf sakis3g.tar.gz
sudo chmod +x sakis3g
```
Po podłączeniu i uruchomieniu `lsusb` powinno się pojawić:
```
Bus 001 Device 011: ID 12d1:14fe Huawei Technologies Co., Ltd.
```
extract modeswitch config:
```
$ sudo tar xf /usr/share/usb_modeswitch/configPack.tar.gz 12d1\:14fe -C /usr/share/usb_modeswitch/
```
add line to file `/lib/udev/rules.d/40-usb_modeswitch.rules`:
```
ATTR{idVendor}=="12d1", ATTR{idProduct}=="14fe", RUN+="usb_modeswitch '/%k'"
```
reboot and dongle0 detected by asterisk

Po ponownym uruchomieniu `lsusb` powinno się pokazać
```
Bus 001 Device 006: ID 12d1:1506 Huawei Technologies Co., Ltd. E398 LTE/UMTS/GSM Modem/Networkcard
```
W celu podłączenia do internetu idziemy do folderu umtskeeper i uruchamiamy
```
./sakis3g connect USBINTERFACE="0" APN="internet" OTHER="USBMODEM" USBMODEM="12d1:1506"
```
(12d1:1506 jest to vid i pid; alternatywnie, aplikacja tekstowa `./sakis3g --interactive`)
(źródła [tu](https://www.instructables.com/id/Raspberry-Pi-as-a-3g-Huawei-E303-wireless-Edima/) oraz [tu](https://askubuntu.com/a/1068056) )
