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

# 3. Digital Input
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

# 4. Motion detection

In this example we use [DK-EVAL-04A](http://iqrf.org/products/development-tools/development-kits/dk-eval-04a) development kit as a remote node and [Zilog ePIR – SparkFub – SEN-09587](https://www.sparkfun.com/datasheets/Sensors/Proximity/SEN-09587-PS0284.pdf)

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePir.jpg?raw=true" height="300">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePIR_bb.png?raw=true" height="300">

####[Link to Fritzing scheme](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/iqrf_ePIR.fzz)

###4.1. DPA Framework commands
1. [Install IQRF IDE](http://iqrf.org/technology/iqrf-ide)

2. Set all pins as output<br>

<code>NADR=0x0001, PNUM=0x09, PCMD=0x00, HWPID=0xFFFF, Data=00.21.00.01.10.00.02.FC.00.</code>

2. Set C2 pin as input<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_C2_In.PNG?raw=true" height="70">

3. Request all pins state<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Get_Pins_State.PNG?raw=true" height="70">

4. Analyse received packet<br>
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/HowTo/IQRF_External_Devices/Iqrf_Packet_C2_Input.PNG?raw=true" height="450">

The second bite at PDATA[2] is one when the button is pressed and zero when the button is released.







