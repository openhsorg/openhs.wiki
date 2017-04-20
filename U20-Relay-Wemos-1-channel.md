<img src="images/Symbols/unitStatus_idea.png" height="20" align="right">
IOT Wifi relay managable by MQTT messages.

## Related to User Stories

# A Prototype

<img src="images/Units/U20/U20_Assembly.jpg" height="300" align="center">

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | -20/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="images/Units/U20/Wemos_D1_mini.jpg" height="100">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="images/Units/U20/relay_shield.jpg" height="100">   | [DHT Relay Shield](https://www.wemos.cc/product/relay-shield.html)||| 3 |
|  <img src="images/Units/U1/PowerCable.jpg" height="100">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| <img src="images/Symbols/software.png" height="80">  | [sketch_u20_relay_1_channel.ino](https://github.com/openhsorg/openhs/blob/master/hardware_units/u20_relay_wemos_1_channel/sketch_u20_relay_1_channel/sketch_u20_relay_1_channel.ino) | | | |
|<img src="images/Symbols/software.png" height="80">|[Adafruit_Sensor Library](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/Adafruit_Sensor)||||
|<img src="images/Symbols/software.png" height="80">|[MQTT Library](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini/MQTT)||||
| Sum | | | | 16 |

## 3 Assemble parts
<img src="images/Units/U20/U20_Assembly.jpg" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in power adapter.

## 4 Upload software
1. [Please use Arduino IDE for Wemos D1 mini...](https://github.com/openhsorg/openhs/wiki/Developer-Tools#2-arduino-ide---httpswwwarduinoccenguidehomepage)
2. Instal Adafruit_Sensor and MQTT libraries.  [Source codes here...](https://github.com/openhsorg/openhs/tree/master/hardware_units/libraries/Wemos_D1_mini)
2. Use [sketch_u20_relay_1_channel.ino](https://github.com/openhsorg/openhs/blob/master/hardware_units/u20_relay_wemos_1_channel/sketch_u20_relay_1_channel/sketch_u20_relay_1_channel.ino) source code.  In the code change parameters specifying your Internet connection:
<br>
<code>const char* host = "192.168.1.1";</code><br>
<code>const char* ssid = "xxx";</code><br>
<code>const char* password = "xxx";</code><br>
4. Build and upload software to Wemos

## 5 Specification of MQTT message
This sensor expects text MQTT message.  Not specified yet.
