![Systems Architecture](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Hardware_Concept.png?raw=true)

The OpenHS is a set of **Hardware Units** (small computers) connected via home wifi. The number of these units is not limited, you can connect one, two, or more units based on your needs.  Each unit has connected **Sensor Unit** (for measurement), **Action Unit** (for turning on/of) or any other **Periphery** (TV, disc, boiler, etc..). Sensor units can be connected directly via cable (USB, wire) or via radio mesh.

An **User Interface** is done via any your device connected to wifi (PC, notebook, tablet, phone, etc...) just simply via Internet Browser displaying any interface you need. One of many examples is meteostation display.

![User Interface](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Meteo_UI.png?raw=true)

So how can OpenHS laying on your desk looks like? There is a picture:
![OpenHS](https://github.com/openhsorg/openhs_documents/blob/master/openhsorg_web_images/OpenHS_Components.png?raw=true)

**OpenHS software** is Java OSGi based software on computer units ensuring any systems logic. [There you can find detail architecture of Computer Units Software.](https://github.com/openhsorg/openhs/wiki/OpenHS-Core-Architecture)
Besides that **Sensor Units** are microchip based units with OpenHS or 3rd parties **Drivers**. For example Arduino Sensor unit need software for sensor reading.


