<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_prot.png?raw=true" height="20" align="right">
IOT Wifi sensor measures temperature and sends MQTT message with temperature.

## Related to User Stories

1. [_US 3.1 Temperature information_](https://github.com/openhsorg/openhs/wiki/US3:-Information-Availability#us-31-temperature-information)

# A Prototype

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/U19_Assembly.jpg?raw=true" height="300" align="center">

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | -20/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/Wemos_D1_mini.jpg?raw=true" height="80">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/D1mini_DHT22_Shield_clean.jpg?raw=true" height="100">   | [DHT Pro Shield](https://www.wemos.cc/product/dht-pro-shield.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="80">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">  | [sketch_u19_temp_sensor.ino] (https://github.com/openhsorg/openhs/blob/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/sketch_u19_temp_sensor/sketch_u19_temp_sensor.ino) | | | |
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[Adafruit_Sensor Library] (https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/Adafruit_Sensor)||||
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[DHT Library] (https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/DHT)||||
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[MQTT Library] (https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/MQTT)||||
| Sum | | | | 16 |

## 3 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/U19_Assembly.jpg?raw=true" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in power adapter.

## 4 Upload software
1. [Please use Arduino IDE for Wemos D1 mini...](https://github.com/openhsorg/openhs/wiki/Developer-Tools#2-arduino-ide---httpswwwarduinoccenguidehomepage)
2. Instal Adafruit_Sensor, DHT and MQTT libraries.  [Source codes here...](https://github.com/openhsorg/openhs/tree/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/libraries)
2. Use [sketch_u19_temp_sensor.ino](https://github.com/openhsorg/openhs/blob/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/sketch_u19_temp_sensor/sketch_u19_temp_sensor.ino) source code.  In the code change parameters specifying your Internet connection:
<br>
<code>const char* host = "192.168.1.1";</code><br>
<code>const char* ssid = "xxx";</code><br>
<code>const char* password = "xxx";</code><br>
4. Build and upload software to Wemos

## 5 Specification of MQTT message
This sensor sends text MQTT message.  Not specified yet.

