Set GPIO 2 for output:

```
echo "2" > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio2/direction
```

Check the current value:

```
cat /sys/class/gpio/gpio2/value
```

Turn the pump on and off:

```
echo "1" > /sys/class/gpio/gpio2/value
echo "0" > /sys/class/gpio/gpio2/value
```

Release the pin in the end:

```
echo "2" > /sys/class/gpio/unexport
```


***

```
sudo pip3 install RPi.GPIO
```