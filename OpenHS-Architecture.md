## General Concept

![Systems Architecture](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Hardware_Concept.png?raw=true)

The OpenHS is a set of **Hardware Units** (small computers) connected via home wifi. The number of these units is not limited, you can connect one, two, or more units based on your needs.  Each unit has connected **Sensor Unit** (for measurement), **Action Unit** (for turning on/of) or any other **Periphery** (TV, disc, boiler, etc..). Sensor units can be connected directly via cable (USB, wire) or via radio mesh.

An **User Interface** is done via any your device connected to wifi (PC, notebook, tablet, phone, etc...) just simply via Internet Browser displaying any interface you need. One of many examples is meteostation display.

![User Interface](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Meteo_UI.png?raw=true "title-1") ![User Interface2](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Meteo2_UI.png?raw=true "title-2")

So how can OpenHS lying on your desk looks like? There is a picture:
![OpenHS](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Components.png?raw=true)

## Software Architecture

OpenHS core software are Java based OSGi modules installed on Computer Units. 

There are some repositories based on the kind of modules:
* [Core modules](https://github.com/openhsorg/openhs/tree/master/modules)
* [Application modules (anything what is not core)](https://github.com/openhsorg/openhs_apps)

####Core Software Architecture####

![https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Architecture/Component_diagram.png?raw=true](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Architecture/Component_diagram.png?raw=true)


