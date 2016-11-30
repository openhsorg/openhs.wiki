<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_idea.png?raw=true" height="20" align="right">
IOT Wifi push button sends MQTT message with push event.

## Related to User Stories

# A Prototype

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U17/U17_Assembly.png?raw=true" height="300" align="center">

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | 0/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U17/Wemos_D1_mini.jpg?raw=true" height="100">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U17/wemos_button_shield.jpg?raw=true" height="100">   | Button Shield||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">  | [sketch_u17_push_button_wemos.ino] (https://github.com/openhsorg/openhs/blob/master/hardware_units/u17_push_button_wemos/sketch_u17_push_button_wemos.ino) | | | |
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[Adafruit_Sensor Library] (https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/Adafruit_Sensor)||||
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[MQTT Library] (https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/MQTT)||||
| Sum | | | | 16 |

## 3 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U17/U17_Assembly.png?raw=true" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in power adapter.

## 4 Upload software
1. [Please use Arduino IDE for Wemos D1 mini...](https://github.com/openhsorg/openhs/wiki/Developer-Tools#2-arduino-ide---httpswwwarduinoccenguidehomepage)
2. Instal Adafruit_Sensor, DHT and MQTT libraries.  [Source codes here...](https://github.com/openhsorg/openhs/tree/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/libraries)
2. Use TBD source code.  In the code change parameters specifying your Internet connection:
<br>
<code>const char* host = "192.168.1.1";</code><br>
<code>const char* ssid = "xxx";</code><br>
<code>const char* password = "xxx";</code><br>
4. Build and upload software to Wemos

## 5 Specification of MQTT message
This sensor sends text MQTT message.  Not specified yet.


