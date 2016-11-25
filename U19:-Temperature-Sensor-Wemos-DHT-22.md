<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_idea.png?raw=true" height="20" align="right">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/U19_Assembly.jpg?raw=true" height="300" align="center">

IOT Wifi sensor measures temperature and sends MQTT message with temperature.

# A Prototype

## 1 Parameters
| Parameter  | value |
| ------------- | ------------- |
|  Wifi | Home wifi|
|  Temperature | -20/80|

## 2 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/Wemos_D1_mini.jpg?raw=true" height="100">   | [Wemos D1 mini](https://www.wemos.cc/product/d1-mini.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/D1mini_DHT22_Shield_clean.jpg?raw=true" height="100">   | [DHT Pro Shield](https://www.wemos.cc/product/dht-pro-shield.html)||| 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| Sum | | | | 90 |

## 3 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U19/U19_Assembly.jpg?raw=true" height="300" align="center">

1. Solder connectors to both boards.
2. Assemble together.
3. Plug-in power adapter.

## 4. Software
### 4.1 Software binaries
1. Sensor software:
2. OpenHS compatible release:

### 4.2 Software sources
1. Sensor sources: [4d0203a4a35e1c1d556b121efe6702daa07ab5b0](https://github.com/openhsorg/openhs/commit/4d0203a4a35e1c1d556b121efe6702daa07ab5b0)
2. OpenHS compatible commit: [4d0203a4a35e1c1d556b121efe6702daa07ab5b0](https://github.com/openhsorg/openhs/commit/4d0203a4a35e1c1d556b121efe6702daa07ab5b0)

### 4.3 Tools & Libraries
1. [Arduino IDE](https://github.com/openhsorg/openhs/wiki/Developer-Tools#2-arduino-ide---httpswwwarduinoccenguidehomepage) 
2. Arduino DHT Library
3. Arduino MQTT Library

### 5.2 Software for sensor

