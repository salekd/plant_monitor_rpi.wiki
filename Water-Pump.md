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

Install the python package for controlling GPIO pins.

```
sudo pip3 install RPi.GPIO
```

The following script pumps water in case the moisture gets below a predefined threshold 
https://github.com/salekd/plant_monitor_rpi/blob/master/pump.py

Edit crontab

```
crontab -e
```

and add the following line to schedule automatic watering

```
30 * * * * cd /home/pi/plant_monitor_rpi && /usr/bin/python3 pump.py
```