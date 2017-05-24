[Home](https://github.com/MetiumIoT/Metium/wiki) ‹‹

## Katalogi 
* /bat - skrypty
* /opt - dane + program irsmadar

## Autostart
/etc/rc.local  
```
/DietPi/dietpi/dietpi-services start
/bat/irsrestart
exit 0
```

## Skrypty /bat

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
rm ./irsmobile.1
mv ./irsmobile ./rcpmobile.1
wget http://emadar.eu/demo/irsmobile
chmod a+x ./irsmobile
./irsstart
echo done
#./irsmobile  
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