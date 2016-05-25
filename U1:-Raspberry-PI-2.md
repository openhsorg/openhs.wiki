## 1 List of components
| Picture  | Name |
| ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/raspberrypi.jpeg?raw=true" height="100">   | [Raspberry Pi 2](http://alza.cz)|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/raspberry_case.jpg?raw=true" height="100">   | Raspberry Pi 2 black case|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | Power Cable mini USB|

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="300">

Insert Raspberry into the box and plug-in pover adapter.
## 3. Software setup
### [3.1 Setup Raspbian on Raspberry] (https://github.com/openhsorg/openhs/wiki/Prepare-Raspberry-Pi-SD-card)

--------------
## Setup SD card
Generally use instruction there: [https://www.raspberrypi.org/documentation/installation/installing-images/](https://www.raspberrypi.org/documentation/installation/installing-images/)
Below are verified techniques.

### Setup SD card on Ubuntu computer
1. Download Raspbian image and unzip: [https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/)
2. Create one FAT 32 partition on SD card
  * $ sudo gparted
  * Select SD card and unmount all partition via right click
  * Delete all partition
  * Create on FAT 32 partition
3. Remove and reinsert to SD reader of computer
4. Check the card name and umount it if needed
  * $ df -h
  * See what is your SD card e.g. /dev/mmcblk0p1
  * $ sudo umount /dev/mmcblk0p1
  * If there are let's umount all partitions:  $ sudo umount /dev/mmcblk0p2, .../dev/mmcblk0p3, and more...
  * Check if SD is not listed (umounted): $ df -h
5. Write image on SD card
  * $ sudo dd bs=4M if=2015-11-21-raspbian-jessie.img of=/dev/mmcblk0
  * The name of image and /dev/mmcblk0 can differ based on your image and device
  * Notice: Use in the command above all card device path: /dev/mmcblk0, not only one partition: /dev/mmcblk0p1
  * $ sync
  * Remove SD card
6. Extend ext4 partition across whole card
  * Inser SD card
  * $ sudo gparted
  * Select proper device and righ-click on "ext4" partition and select Resize/Move
  * In dialogue drag and move right side of ext4 box till the end of the unallocated space
7. Card is ready for your Raspberry Pi

## After firs boot
1. Basic login is: pi:raspberry
2. Run config: [$ raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "boot_behaviour" section for setup always booting to GUI.
3. Run config: [$ raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "Expand filesystem" to enable large SD CARD accessible.
4. Run config: [$ raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "Advanced Options" for SSH enable and more...

## Run OpenHS setup script on the Raspberry. [Link there...](https://github.com/openhsorg/openhs/blob/master/computer_units/computer_unit_r/computer_unit_r_setup.sh)
  * Script will ask for new unit name, new user and login. User is set with admin privileges.
  * Script will update Raspberry
  * Script will setup basic software

