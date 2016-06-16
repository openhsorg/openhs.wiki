##### Table of Contents  
[Headers](##Software Architecture)  
[Emphasis](#emphasis)  
...snip...    
<a name="headers"/>
## Headers

## OpenHS Concept

OpenHS is a bunch of **Computer Units** connected via wifi to home router. These units are small computers (RaspberryPi, Beaglebone, Bannana...) performing any logic and Internet access. 

![Systems Architecture](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Hardware_Concept.png?raw=true)

Computer units have connected **Sensor/Action Units** performing simple tasks (measurement, switching, etc..) or other **Peripheries** like printers, TV, boilers and so on. All these devices are connected via cable (USB, wire) or via radio mesh.

![OpenHS](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Components.png?raw=true)

An **User Interface** is done via any your device connected to wifi (PC, notebook, tablet, phone, etc...) via Internet Browser displaying any interface you need. One of many examples is meteostation display.

<img src="https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Meteo_UI.png?raw=true" height="400" align="left">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Meteo2_UI.png?raw=true" height="400">

## Requirements Development
We develop this system for people (let's call them users). So it's a highly important to define their needs and develop them to specific achievable requirements. The picture shows a principle of simple tree: 
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Requirements_Development.png?raw=true">
Requirements tree you can see on our Wiki home page in section [User Stories](https://github.com/openhsorg/openhs/wiki)

##Units Development
To ensure fast and growing development of prototypes we came up with a system of units development that enables a reuse of units into new evolution. Existing prototype can be always reused in any new prototype.
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units_Development.png?raw=true">
OpenHS units you can see on our Wiki home page in section [OpenHS Units](https://github.com/openhsorg/openhs/wiki)

## Software Architecture

OpenHS core software is based on Java OSGi modules and runs on each Computer Unit. We distinguish "Core Modules" running on each unit and "Application Modules" running where is this module needed.

Our repositories:
* [OpenHS Core Modules](https://github.com/openhsorg/openhs/tree/master/modules)
* [OpenHS Application Modules (anything what is not core)](https://github.com/openhsorg/openhs_apps)

Scheme of OpenHS Core Modules:
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Architecture/Component_diagram.png?raw=true" height="600">
