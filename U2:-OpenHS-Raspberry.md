<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_prot.png?raw=true" height="20" align="right">

OpenHS computer unit based on [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2) unit. Unit is wifi connected to home router and contains OpenHS core modules. 

## 1. List of components
Please use components in the list. A click on component redirects you to the component itself.

| Picture  | Name | Parameters | Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="100">   | [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2)||| 90 |
| Sum | | | | 90 |

## 2 Assemble parts
Use [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2) unit which is fully prepared and installed unit.
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/U2_Assembly.png?raw=true" height="300" align="middle">

## 3. Software setup
Use [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2) unit which is fully prepared and installed unit and continue with following tasks:

Open Terminal and use following commands:
```
$ wget -N https://raw.githubusercontent.com/openhsorg/openhs/master/tools/openhs_setup.sh 
$ sudo chmod +x openhs_setup.sh
$ ./openhs_setup.sh
```
These commands create **openhs** folder in **home** folder and run openhs itself.  Open web browser on any device connected to you router an enter address <code>http://localhost:7070</code> where **localhost** must be replaced by IP address of this computer unit. Then you should see OpenHS welcome screen.
