MQTT (MQ Telemetry Transport) is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol.

http://mqtt.org/



***
### Mosquitto

https://mosquitto.org/

https://mosquitto.org/man/mqtt-7.html

```
brew install mosquitto
#brew services start mosquitto
#mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
/usr/local/sbin/mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
```

Publicly available Mosquitto MQTT server/broker: http://test.mosquitto.org/

```
mosquitto_sub -h test.mosquitto.org -t "salekd/iot_kafka/plant_monitor" -v
```



***
### Eclipse Paho

Eclipse Paho MQTT Python client library: https://pypi.org/project/paho-mqtt/

```
sudo pip3 install paho-mqtt
```