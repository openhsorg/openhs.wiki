OpenHS computer unit based on Raspberry Pi. Unit is wifi connected to home router and contains OpenHS core modules. 

## 1. List of components
| Picture  | Name | Parameters | Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="100">   | [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2)||| 90 |
| Sum | | | | 90 |

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/U2_Assembly.png?raw=true" height="300" align="middle">

1. Use [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2) unit. This unit has to be fully installed.
2. Plug in ConnectIT USB dongle.

## 3. Software modules
| SW module | Version | Remarks |
| ------------- | ------------- | ------------- |
| OpenHS core | latest | [Link to setup script...](https://github.com/openhsorg/openhs/tree/master/hardware_units/computer_unit_r) |

## 4. Software setup
### 4.1 Have prepared 
[U1:Raspberry Pi - software setup](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2#3-software-setup)
### 4.1 Install OpenHS on the module

1.Open Terminal and use following commands: 

<code>https://raw.githubusercontent.com/openhsorg/openhs/master/tools/openhs_setup.sh</code>

2. Run OpenHS setup script on the Raspberry. [Link there...](https://github.com/openhsorg/openhs/tree/master/hardware_units/computer_unit_r)
  * Script will ask for new unit name, new user and login. User is set with admin privileges.
  * Script will update Raspberry
  * Script will setup basic software
3. Open web browser an enter address: `http://localhost:7070/openhs`
4. You see the OpenHS admin page

## 5. Links
1. [OpenHS Home](https://github.com/openhsorg/openhs/wiki)
2. [OpenHS Architecture](https://github.com/openhsorg/openhs/wiki/OpenHS-Architecture)
3. [OpenHS Software Core Architecture](https://github.com/openhsorg/openhs/wiki/OpenHS-Software-Core-Architecture)
