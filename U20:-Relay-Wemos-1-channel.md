<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_idea.png?raw=true" height="20" align="right">
IOT Wifi relay managable by MQTT messages.

## Related to User Stories

# A Prototype

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U20/U20_Assembly.jpg?raw=true" height="300" align="center">

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | -20/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U20/Wemos_D1_mini.jpg?raw=true" height="100">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U20/relay_shield.jpg?raw=true" height="100">   | [DHT Relay Shield](https://www.wemos.cc/product/relay-shield.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">  | [sketch_u19_temp_sensor.ino](https://github.com/openhsorg/openhs/blob/956d620aff4b21a115776ce2db124b12a28e7ae0/hardware_units/u19_temperature_sensor_wemos_dht22/sketch_u19_temp_sensor/sketch_u19_temp_sensor.ino) | | | |
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[Adafruit_Sensor Library](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/Adafruit_Sensor)||||
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[DHT Library](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/DHT)||||
|<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/software.png?raw=true" height="80">|[MQTT Library](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/MQTT)||||
| Sum | | | | 16 |

## 3 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U20/U20_Assembly.jpg?raw=true" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in power adapter.

## 4 Upload software
TBD

## 5 Specification of MQTT message
This sensor sends text MQTT message.  Not specified yet.


