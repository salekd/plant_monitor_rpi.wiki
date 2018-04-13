### Wiring



***
### IO pin control from the command line

Set GPIO 18 for output:

```
echo "18" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio18/direction
```

Check the current value:

```
cat /sys/class/gpio/gpio18/value
```

Turn the pump on and off:

```
echo "1" > /sys/class/gpio/gpio18/value
echo "0" > /sys/class/gpio/gpio18/value
```

Release the pin in the end:

```
echo "18" > /sys/class/gpio/unexport
```



***
### Automated plant watering

```
sudo pip3 install RPi.GPIO
```

`crontab -e`

```
30 * * * * cd /home/pi/plant_monitor_rpi && /usr/bin/python3 pump.py
```