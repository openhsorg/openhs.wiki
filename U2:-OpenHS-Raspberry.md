## 1. List of components
| Picture  | Name |
| ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="100">   | [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2)|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/WIFI_mini_connectIT.jpg?raw=true" height="100">   | ConnectIT USB dongle|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | Power Cable mini USB|

## 2. Hardware setup
### 2.1 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/U2_Assembly.png?raw=true" height="300" align="middle">

Insert Raspberry into the box and plug-in pover adapter.
## 3. Software setup
### 3.1 Install OpenHS on the module

1. Run OpenHS setup script on the Raspberry. [Link there...](https://github.com/openhsorg/openhs/blob/master/computer_units/computer_unit_r/computer_unit_r_setup.sh)
  * Script will ask for new unit name, new user and login. User is set with admin privileges.
  * Script will update Raspberry
  * Script will setup basic software
### 3.2 Run OpenHS
1. Turn on Raspberry
2. On any your device connected to local net open web browser an enter address: `http://localhost:7070/openhs`
3. You see the OpenHS admin page
