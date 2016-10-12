OpenHS computer unit based on Raspberry Pi. Unit is wifi connected to home router and contains OpenHS core modules. 

## 1. List of components
| Picture  | Name | Parameters | Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="100">   | [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2)||| 90 |
| Sum | | | | 90 |

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/U2_Assembly.png?raw=true" height="300" align="middle">

Use [U1:Raspberry Pi](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2) unit which is fully prepared and installed unit.

## 3. Software setup
.1. Open Terminal and use following commands:
```
$ wget -N https://raw.githubusercontent.com/openhsorg/openhs/master/tools/openhs_setup.sh 
$ sudo chmod +x openhs_setup.sh
$ ./openhs_setup.sh
```
These commands create "openhs" folder in home and run openhs itself. 

2. Open web browser an enter address <code>http://localhost:7070</code>.Jou should see OpenHS welcome screen.

## 4. Links
1. [OpenHS Home](https://github.com/openhsorg/openhs/wiki)
2. [OpenHS Architecture](https://github.com/openhsorg/openhs/wiki/OpenHS-Architecture)
3. [OpenHS Software Core Architecture](https://github.com/openhsorg/openhs/wiki/OpenHS-Software-Core-Architecture)
