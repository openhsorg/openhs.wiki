<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_prot.png?raw=true" height="20" align="right">
IOT Wifi sensor measures temperature and sends MQTT message with temperature.

## Related to User Stories

1. [_US 3.1 Temperature information_](https://github.com/openhsorg/openhs/wiki/US3:-Information-Availability#us-31-temperature-information)

# A Prototype

<img src="images/Units/U19/U19_Assembly.jpg" height="300" align="center">

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | -20/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="images/Units/U19/Wemos_D1_mini.jpg" height="80">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="images/Units/U19/D1mini_DHT22_Shield_clean.jpg" height="100">   | [DHT Pro Shield](https://www.wemos.cc/product/dht-pro-shield.html)||| 3 |
|  <img src="images/Units/U1/PowerCable.jpg" height="80">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| <img src="images/Symbols/software.png" height="80"> | [Arduino IDE - latest version ](https://github.com/openhsorg/openhs/wiki/Developer-Tools) | | | |
| <img src="images/Symbols/software.png" height="80"> | [Wemos library for Arduino IDE ](https://github.com/openhsorg/openhs/wiki/Developer-Tools) | | | |
| <img src="images/Symbols/software.png" height="80"> | [Homie 1.5.0 library](https://github.com/marvinroger/homie-esp8266/blob/528a4f77c6371366847ebf4def6aba942dfd0c4c/docs/2.-Getting-started.md) | | | |
| <img src="images/Symbols/software.png" height="80"> | [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor) | | | |
| <img src="images/Symbols/software.png" height="80"> | [DHT Sensor library](https://github.com/adafruit/DHT-sensor-library) | | | |
| <img src="images/Symbols/software.png" height="80">  | [sketch_u19_temp_sensor.ino](https://github.com/openhsorg/openhs/blob/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/sketch_u19_temp_sensor/sketch_u19_temp_sensor.ino) | | | |
| Sum | | | | 16 |

## 3 Hardware

<img src="images/Units/U19/U19_Assembly.jpg" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in to computer USB.

## 4 Software

### 4.1 General software and libraries

1. [Install Arduino IDE ](https://github.com/openhsorg/openhs/wiki/Developer-Tools)
2. [Install Wemos Library for Arduino IDE ](https://github.com/openhsorg/openhs/wiki/Developer-Tools)
3. [Install Homie 1.5.0 library for Arduino including dependencies ](https://github.com/marvinroger/homie-esp8266/blob/528a4f77c6371366847ebf4def6aba942dfd0c4c/docs/2.-Getting-started.md)
4. [Install Adafruit Unified Sensor Library](https://github.com/adafruit/Adafruit_Sensor)
5. [Install DHT Sensor library](https://github.com/adafruit/DHT-sensor-library)

### 4.2 Sketch

1. Upload sketch [sketch_u17_push_button_wemos.ino](https://github.com/openhsorg/openhs/blob/master/hardware_units/u17_push_button_wemos/sketch_u17_push_button_wemos.ino)

### 4.3 Configure thing

#### 4.3.1 First boot

1. First boot switches unit into **configuration mode** when it is accessible as an **access point (AP)**.  The Wemos builtin LED lights on.  
2. Connect directly into this AP, the password is the number of AP. For example, if the AP is named **Homie-15889de0**, the AP password is **15889de0**
3. Create **config.json** file with following content (enter your real wifi ssid and password and also MQTT host):
```
{
  "name": "Temperature kitchen",
  "wifi": {
    "ssid": "*****",
    "password": "*****"
  },
  "mqtt": {
    "host": "192.168.1.197",
    "port": 1883
  },
  "ota": {
    "enabled": false
  }
}  
```  
4. Upload **config.json** to AP via terminal:
```
curl -X PUT http://homie.config/config --header "Content-Type: application/json" -d @config.json
```
4. Now unit reboots int **normal mode** and is connected to your WIFI and MQTT servers.
5. More info:

* [Homie Getting Started](https://github.com/marvinroger/homie-esp8266/blob/528a4f77c6371366847ebf4def6aba942dfd0c4c/docs/2.-Getting-started.md)
* [Homie configuration API](https://github.com/marvinroger/homie-esp8266/blob/528a4f77c6371366847ebf4def6aba942dfd0c4c/docs/6.-Configuration-API.md)

#### 4.3.2 Normal boot (connected into Wifi and MQTT servers)
Any further reboot into normal mode automatically connects unit to your WIFI and MQTT servers even after reloading sketch in unit.

1. Subscribe to get temperature (15889de0 = specific device number).
```
$ mosquitto_sub -d -t devices/15889de0/temperature/degrees
```

2. Subscribe to get humidity (15889de0 = specific device number).
```
$ mosquitto_sub -d -t devices/15889de0/temperature/humidity
```

3. Restart or Reset (15889de0 = specific device number):

```
$ mosquitto_pub -d -t devices/15889de0/button/message/set -m "reset"
```

4. Switching back to **configuration mode** is required for changing credentials (15889de0 = specific device number):

```
$ mosquitto_pub -d -t devices/15889de0/button/message/set -m "configuration mode"
```

**!!Note bug:** After flasshing software please use minimally once the hardware restart button otherwise programmaticall restart will freeze.

## 5 Specification of MQTT message

This unit supports [Homie convention](https://github.com/marvinroger/homie/tree/master)
