## OpenHS Concept

OpenHS is a bunch of **Computer Units** connected via wifi to home router. These units are small computers (RaspberryPi, Beaglebone, Bannana...) performing any logic and Internet access.

![Systems Architecture](images/Architecture/OpenHS_Hardware_Concept.png)

Computer units have connected **Sensor/Action Units** performing simple tasks (measurement, switching, etc..) or other **Peripheries** like printers, TV, boilers and so on. All these devices are connected via cable (USB, wire) or via radio mesh.

![OpenHS](images/Architecture/OpenHS_Components.png)

An **User Interface** is done via any your device connected to wifi (PC, notebook, tablet, phone, etc...) via Internet Browser displaying any interface you need. One of many examples is meteostation display.

<img src="images/Architecture/OpenHS_Meteo_UI.png" height="400" align="left">

<img src="images/Architecture/OpenHS_Meteo2_UI.png" height="400">

## Software Architecture

OpenHS core software is based on Java OSGi modules and runs on each Computer Unit. We distinguish "Core Modules" running on each unit and "Application Modules" running where is this module needed.

Our repositories:
* [OpenHS Core Modules](https://github.com/openhsorg/openhs/tree/master/modules)
* [OpenHS Application Modules (anything what is not core)](https://github.com/openhsorg/openhs_apps)

Scheme of OpenHS Core Modules:
![](images/Architecture/Component_diagram.png)
