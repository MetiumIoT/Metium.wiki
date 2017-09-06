[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹
# Struktura
* Program: ``/opt/madar/irsmadar``
* Katalog roboczy: ``/opt/madar/``
* Katalog ze skryptami: ``/bat``

# Ustawienia
## Data i godzina
Należy ustawić datę i godzinę:
* date --set YYYY-MM-DD
* date --set HH:MM:SS


## Katalogi 
Należy założyć katalogi:
* /bat - skrypty
* /opt/madar - dane + program irsmadar

## Biblioteki ssl i crypto
Należy stworzyć linki symboliczne 
* ln -s /usr/lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 /usr/lib/libcrypto.so
* ln -s /usr/lib/arm-linux-gnueabihf/libssl.so.1.0.0 /usr/lib/libssl.so
## Autostart
Dodany zapis pozwala na to, by program uruchamiał się po restarcie raspberry:

/etc/rc.local  
```
/bat/irsrestart
```

## Skrypty /bat
Do katalogu /bat wgrać skrypty ([Do pobrania skrypty /bat](https://github.com/MetiumIoT/Metium/tree/master/install)):

irsstart
```
#!/bin/bash
cd /opt/madar/
echo "start irsmadar $(date)" >> /bat/mob.log
./irsmadar -d  PORT 80  >> irsmob.log
```      

irsrestart
```
#!/bin/bash
/bat/mwatchdog kill
/bat/irsstop
cd /opt/madar/
echo "restart irsmadar $(date)" >> /bat/mob.log
./irsmadar -d  PORT 80  >> irsmob.log
/bat/irswatchdog    
```

irsupdate
```
./irsstop
cd /opt/madar
rm ./irsmadar.1
mv ./irsmadar ./rcpmadar.1
wget http://emadar.eu/demo/irsmadar
chmod a+x ./irsmadar
cd /bat
./irsstart
echo done
#./irsmadar  
```

irswatchdog
```                                            
#!/bin/bash
cd /bat
echo "start irswatchdog $(date)" >> mwatchdog.log
./mwatchdog  80   
```

mwarchdog
```
#!/bin/bash
AAA=1
if [ "$1" =  "kill" ]; then
 echo "kill"
 pid=`ps ax | awk '(($6 ~ /mwatchdog/)  && ($7 != "kill") ) { print $1 }'`
 echo $pid
 kill -9 $pid 
 exit 1
fi
 
if [ "x$2" != "x--" ]; then
echo "start watchdog $1 $(date)" >>/bat/mwatchdog.log
$0 $1 -- 1>>/bat/mwatchdog.log  2>/dev/null &
exit 0
fi

while [ $AAA -eq 1 ]; 
  do
   echo start watchdog $1 $(date)
  sleep 60
  while [ $?  -eq 0 ];
    do 
      sleep 120
      echo "test watchdog $(date)"
      wget -q -t 1   -O - http://127.0.0.1:$1/favicon.ico >/dev/null
    done
    echo "stop watchdog $? $(date)"
    /bat/irsstop
    sleep 2
    /bat/irsstart

done  
```

## Serwer - usługi

* zip  
* ssh
* mc   
* ps   
* curl (wget)
* firewall   - ???