<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/iqrf_sensor.jpg" height="400">

This is a radio sensor unit providing information about temperature, move detection and light sensor.  The unit is a small box fed by small battery that you can put to every room or outside of your house.

## 1 List of components
| Picture  | Name | Pcs | $ |
| ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/iqrf-tr-72da.png?raw=true" height="100">   | [Iqrf TR-72D](http://iqrf.com)| 1 | 30 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/kon-rasp-01.jpg?raw=true" height="100">   | [Connector KON-SIM-02](http://www.iqrf.org/products/accessories/connectors/kon-sim-02)| 1 | 10 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/battery.jpg?raw=true" height="100">   | [BK-CR2032](http://www.iqrf.org/products/accessories/batteries/bk-cr2032) | 1 | 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/LM35.jpg?raw=true" height="100">   | [Thermistor LM-35](http://www.ti.com/lit/ds/symlink/LM35.pdf) | 1 | 10 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/miniPhotocell.jpg?raw=true" height="100">   | [Mini Photocell – SparkFun – SEN-09088](http://cdn.sparkfun.com/datasheets/Sensors/LightImaging/SEN-09088.pdf) | 1 | 3 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/epir-500x500.jpg?raw=true" height="100">   | [ePIR – SparkFub – SEN-09587](https://www.sparkfun.com/datasheets/Sensors/Proximity/SEN-09587-PS0284.pdf) | 1 | 10 |
| Sum | | | 66 |

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/U14_Assembly.png?raw=true" height="300">

## 3 Hardware scheme

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/U14_bb.png?raw=true" height="300">

[Link to Fritz scheme] (https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U14/U14.fzz)

## 4. Software setup

### 4.1. Communication with sensor via DPA

#### 4.1.1 Load software

1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Download from IQRF or take a look at your IDE install content and include to your DPA project these two files:<br>
<code>GeneralHWP-Coordinator-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>GeneralHWP-Node-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>[CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c)</code><br>

3. Compile *.c file to *.hex and upload to node. Also uploade HWP to coordinator.<br>
Detail instruction how to do it: [Video Tutorial] (https://youtu.be/-3mQgg8k-lU) 

#### 4.1.2 Setup sensor ports

1. Set PORTA.0 (C2), PORTA.4 (C5) and PORTC.3 (C6) as inputs and PORTC.2 (C2) as output<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x00, HWPID=0xFFFF, Data=00.01.01.</code>

2. Set PORTC.2 (C2) to HIGH <br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x01, HWPID=0xFFFF, Data=02.04.04.</code>

#### 4.1.3 Read temperature

1. Get PORTA.4 (C5) status.  For PNUM see comments in [CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c).<br>
<code>NADR=0x0001, PNUM=0x20, PCMD=0x00, HWPID=0xFFFF</code>

2. Analyse received packet<br>
There are two bytes with 10b ADC result from PORTA.4 (C5). The value is changing by the temperature.

#### 4.1.4 Read photoresistor

1. Get PORTA.0 (C1) status.  For PNUM see comments in [CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c).<br>
<code>NADR=0x0001, PNUM=0x21, PCMD=0x00, HWPID=0xFFFF</code>

2. Analyse received packet<br>
There are two bytes with 10b ADC result from PORTA.0 (C1). The value is changing by the temperature.

#### 4.1.5 Read ePIR status

1. Get all port status<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x02, HWPID=0xFFFF</code>

2. Analyse received packet<br>
The third bite at PDATA[2] is one when no motion detected and zero when motion detected.

