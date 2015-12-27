## Setup SD card on Ubuntu computer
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


