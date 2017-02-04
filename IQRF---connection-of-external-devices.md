# 1. External diod
In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node.

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/external_diod.jpg?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/external_diod_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/external_diod.fzz)

###1.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set C2 pin as output<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Set_Output.PNG?raw=true" height="70">
 
3. Turn on diod<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Diode_On.PNG?raw=true" height="100">

4. Turn off diod<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Diode_Off.PNG?raw=true" height="100">

# 2. External Relay
In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [Grove 1-chanel relay] (http://www.seeedstudio.com/wiki/index.php?title=GROVE_-_Starter_Kit_v1.1b#Grove_-_Relay)

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_relay.png?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_relay_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_relay.fzz)

###2.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set C2 pin as output<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Set_Output.PNG?raw=true" height="70">
 
3. Turn on relay<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Diode_On.PNG?raw=true" height="100">

4. Turn off relay<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Diode_Off.PNG?raw=true" height="100">

# 3. Digital Input - Button
In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and simple push button as a digital input. The button can be replaced by magnetic sensor etc...

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_digital_input_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_digital_input.fzz)

###3.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set C2 pin as input<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_C2_In.PNG?raw=true" height="70">

3. Request all pins state<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Get_Pins_State.PNG?raw=true" height="70">

4. Analyse received packet<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Packet_C2_Input.PNG?raw=true" height="450">

The second bite at PDATA[2] is one when the button is pressed and zero when the button is released.

# 4. Digital Input - Hall sensor
In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [Hall sensor from Keyestudio](http://wiki.keyestudio.com/index.php/Ks0020_keyestudio_Hall_Magnetic_Sensor) as a digital input. The button can be replaced by magnetic sensor etc...

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_digital_input_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_digital_input.fzz)

###4.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set C2 pin as input<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_C2_In.PNG?raw=true" height="70">

3. Request all pins state<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Get_Pins_State.PNG?raw=true" height="70">

4. Analyse received packet<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Packet_C2_Input.PNG?raw=true" height="450">

The second bite at PDATA[2] is one when the button is pressed and zero when the button is released.

# 5. Motion detection

In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [Zilog ePIR – SparkFub – SEN-09587](https://www.sparkfun.com/datasheets/Sensors/Proximity/SEN-09587-PS0284.pdf)

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePir.jpg?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePIR_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePIR.fzz)

###5.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set PORTC.2 pin as output and PORTC.3 as an input<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x00, HWPID=0xFFFF, Data=02.0C.08.</code>

3. Set PORTC.2 pin as HIGH<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x01, HWPID=0xFFFF, Data=02.04.04.</code>

4. Request all pins state<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x02, HWPID=0xFFFF</code>

5. Analyse received packet<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_Packet_ePir.PNG?raw=true" height="450">

The third bite at PDATA[2] is one when no motion detected and zero when motion detected.

#6. Photoresistor

In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [Mini Photocell – SparkFun – GL5528] (http://cdn.sparkfun.com/datasheets/Sensors/LightImaging/SEN-09088.pdf)

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_photoresistor.jpg?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/photoresistor_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/photoresistor.fzz)

###6.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Download from IQRF or take a look at your IDE install content and include to your DPA project these two files:<br>
<code>GeneralHWP-Coordinator-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>GeneralHWP-Node-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>[CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c)</code><br>

3. Compile *.c file to *.hex and upload to node. Also uploade HWP to coordinator.<br>
Detail instruction how to do it: [Video Tutorial] (https://youtu.be/-3mQgg8k-lU) 

4. Set PORTA.0 (C2) pin as input<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x00, HWPID=0xFFFF, Data=00.01.01.</code>

5. Get PORTA.0 (C2) status.  For PNUM see comments in [CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c).<br>
<code>NADR=0x0001, PNUM=0x21, PCMD=0x00, HWPID=0xFFFF</code>

6. Analyse received packet<br>
There are two bytes with 10b ADC result from pin C1 (A0). The value will change by the light coming to photoresistor.

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Photoresistor_Packet.png?raw=true" height="450">

#7. Thermistor

In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [LM35 Thermistor] (http://www.ti.com/lit/ds/symlink/lm35.pdf)

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_thermistor.jpg?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/thermistor_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/thermistor.fzz)

###7.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Download from IQRF or take a look at your IDE install content and include to your DPA project these two files:<br>
<code>GeneralHWP-Coordinator-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>GeneralHWP-Node-STD-SPI-7xD-V223-151023.iqrf</code><br>
<code>[CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c)</code><br>

3. Compile *.c file to *.hex and upload to node. Also uploade HWP to coordinator.<br>
Detail instruction how to do it: [Video Tutorial] (https://youtu.be/-3mQgg8k-lU) 

4. Set PORTA.0 (C2) pin as input<br>
<code>NADR=0x0001, PNUM=0x09, PCMD=0x00, HWPID=0xFFFF, Data=00.01.01.</code>

5. Get PORTA.0 (C2) status.  For PNUM see comments in [CustomDpaHandler-UserPeripheral-ADC.c](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/CustomDpaHandler-UserPeripheral-ADC.c).<br>
<code>NADR=0x0001, PNUM=0x21, PCMD=0x00, HWPID=0xFFFF</code>

6. Analyse received packet<br>
There are two bytes with 10b ADC result from pin C1 (A0). The value is changing by the temperature.

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Thermistor_Packet.png?raw=true" height="450">





