<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Symbols/unitStatus_prot.png?raw=true" height="20" align="right">

<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Prototype.jpg?raw=true" height="300" align="center">

Fully working Raspberry Pi with Raspbian OS, booting into GUI, SSH enabled.

## 1 List of components
| Picture  | Name |Parameters| Pcs | $ |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/raspberrypi.jpeg?raw=true" height="100">   | [Raspberry Pi 2 Model B](https://www.raspberrypi.org/)||| 60 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/raspberry_case.jpg?raw=true" height="100">   | Raspberry Pi 2 black case||| 10 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U2/WIFI_mini_connectIT.jpg?raw=true" height="100">   | ConnectIT USB dongle| WiFi USB 802.11b/g/n, 150 Mb/s, USB 2.0 || 10 |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/PowerCable.jpg?raw=true" height="100">   | [Raspberry Power Supply mini USB](https://www.raspberrypi.org/products/universal-power-supply/) |2.5mA, micro USB|| 10 |
| Sum | | | | 90 |

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="300">

1. Assemble Raspberry into the box.
2. Insert SD card.
3. Plug-in Wifi dongle
4. Plug-in power adapter.

## 3. Software setup
### 3.1 Setup SD card
This chapter has to be done on any external computer. Generally use instruction there: [https://www.raspberrypi.org/documentation/installation/installing-images/](https://www.raspberrypi.org/documentation/installation/installing-images/)

Below are verified steps for Ubuntu 14.04:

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
  * Insert SD card
  * $ sudo gparted
  * Select proper device and righ-click on "ext4" partition and select Resize/Move
  * In dialogue drag and move right side of ext4 box till the end of the unallocated space
7. Card is ready for your Raspberry Pi

### 3.2 After firs boot
Connect keyboard, mouse and monitor to your Raspberry pi and start it.

1. Basic login is: pi:raspberry
2. Run config: [$ sudo raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "Boot Options" section for setup always booting to GUI.
3. Run config: [$ sudo raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "Expand filesystem" to enable large SD CARD accessible.
4. Run config: [$ sudo raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) and select "Advanced Options" for SSH enable and more...
5. Restart...
7. Turn on Wifi (need login to your home router)

The following steps can be done remotely via SSH. For login please do:

 <code>$ ssh pi@raspberry</code>
 <br> or
 <br><code>$ ssh pi@"ip address"</code> 

Then enter passwor for this account. You should see in your remote terminal prompt of raspberry:

 <code>pi@raspberry:~ $</code> 

### 3.3 Update system
1. Run commands:

 <code>$ sudo apt-get update</code>
 <br><code>$ sudo apt-get upgrade</code>
 <br><code>$ sudo rpi-update </code>

2. Restart...

 <code>$ sudo reboot </code>

### 3.4 Add and delete users

 <code>$ sudo adduser username</code>

 Adduser will also create a home directory for the new user at '/home/username'. 
After that you can give them sudo privileges by editing the sudoers file…
 <br><code>$ sudo visudo</code>

 Use the cursor keys to navigate to the line below the entry for pi and copy it exactly, but use your new  username instead of pi.
 <br><code> pi    ALL=(ALL) ALL</code>
 <br><code> john  ALL=(ALL) ALL</code>

 Leave the pi entry there for now. This part of the sudoers file should look something like this, although on different installations the users may be different.Once done, you need to save the sudoers file. This is done with CTRL+O, then CTRL+X.
Now, before we remove the pi username, we need to make sure that the new username you just created is working properly and with sudo privileges. First you’ll have to logout of your pi account.
<br><code> logout</code>

 Then login again using your new username and password…
<br><code> login</code>

 One way to test your new account has sudo access is to attempt to edit the sudoers file…
sudo visudo

 You want to delete any account just logg into the new user account you just created, and typing…
<br><code>$ sudo deluser pi</code> 

 You don’t have to, but if you want to remove the /home/pi directory as well, use…
<br><code>$ sudo deluser -remove-home pi</code>

### 3.5 Change password

 When logged in as the pi user you can change your password with the passwd command.
Enter <code>passwd</code> on the command line and hit Enter. You'll be prompted to enter your current password to authenticate, and then asked for a new password. Hit Enter on completion and you'll be asked to confirm it. Note that no characters will be displayed while entering your password. Once you've correctly confirmed, you'll be shown a success message (passwd: password updated successfully) and the new password will be in effect immediately.If your user has sudo permissions, you can change another user's password with passwd proceeded by the user's username, e.g. sudo passwd bob will allow you to set the user bob's password, and then some additional optional values for the user such as their name. Just hit Enter to skip each of these options.

### 3.6 Change hostname

<code>$ sudo nano /etc/hostname</code>

This file contains only one line - the name of your Pi.  Change the name to whatever you like, but only use the letters 'a' to 'z' (upper or lower), digits '0' to '9', and the dash '-'. Save the file using Ctrl+x, then Y followed by Enter.

There is a second file that also contains the hostname, but it is only there as a workaround for some software.  Therefore you should also edit that file:

<code>$ sudo nano /etc/hosts</code>

Find the line starting with 127.0.0.1, and change the name following it to your new hostname.  Save the file using Ctrl+x, then Y followed by Enter.

Once you have rebooted your Pi, all other computers on your network should see it with the new hostname.  On the Pi itself, you can check your hostname by issuing the following command in a terminal window:

<code>$ hostname</code>

### 3.6 Useful software

1. Instal XRDP software for remote access

 <code>$ sudo apt-get update</code>
 <br><code>$ sudo apt-get install xrdp</code>

2. Config XRDP only if needed

 <code>$ sudo nano /etc/xrdp/xrdp.ini</code>

 The file is divided into different sections, each marked by a name in square brackets. In the [globals] section you can disable compression by setting the bitmap_compression variable to no. This may improve performance as it removes the need for the Pi to perform certain compression tasks which can be CPU intensive. You will likely only see a performance improvement on a very busy Pi.
The Remote Desktop Protocol has three encryption levels: low, medium and high. Low is 40 bit encryption and data is only encrypted from the client to the server. Medium is 40 bit encryption but data is encrypted in both directions. High is 128 bit encryption and like the Medium level is in both directions. To change the security level, modify the crypt_level variable.
In the [xrdp1] section, it is possible to set a default username and password which means that they don’t need to be entered into the xrdp login dialog. If you want to limit access to your Pi then don’t change these variables, though for convenience sake, you may want to change the username to your default user, however note that you can’t enter a different username if you want to login as someone else.

3. Samba
<br><code>$ sudo apt-get install samba samba-common-bin</code>

Samba contains the SMB protocol, support for the Windows naming service (WINS), and support for joining Windows workgroups. A workgroup is a group of computers on a local network that can access eachother's folders. Samba-common-bin contains a tool that you'll need to register users with Samba. 

4. Configure SAMBA to provide external disks in network

 <code>$ sudo leafpad /etc/samba/smb.conf &</code>

 Find the entries for workgroup and wins support, and set them up as follows:

 workgroup = your_workgroup_name
 <br>wins support = yes

 The name of the workgroup can be anything you want, as long as it only contains alphabetical characters, and it   matches the name of the workgroup that you want to join.
 
 You also need to add the following section of code to smb.conf below Share Definitions section:

 [mydisc]
   <br>comment= My disc
   <br>path=/home/my_disc
   <br>browseable=Yes
   <br>writeable=Yes
   <br>only guest=no
   <br>create mask=0777
   <br>directory mask=0777
   <br>public=no
   <br>valid users = pi

 The path should point to the drive or folder that you want to share. Please don't use spaces in the name in  brackets.

 Now type this command in a terminal, and enter pi's password twice:

 <code>$ sudo smbpasswd -a pi</code>

### 3.7 How to backup your SD card image
1. Check the SD card path

<code>$ sudo fdisk -l</code>

Make sure you point dd to the device (e.g. /dev/mmcblk0, /dev/sdd), not the partition (e.g. /dev/mmcblk0p1, /dev/sdd1).

2. Copy image to file

<code>$ sudo dd if=/dev/mmcblk0 of=/path/to/image/file.img bs=4M</bs>

<code>$ sudo sync</code>

3. Calculate SHA1Sum

Calculate the SHA1Sum of the image for future purposes. For huge file like this there’s a chance that it will get damaged when you do a lot of moving and transfer.

<code>$ sha1sum file.img >> file.img.sha1sum</code>

This will save the sha1sum into a file named file.img.sha1sum. After this you can compress it, transfer it, anything. Then, before restoring this image back into SD card, calculate the SHA1 once again and compare it to the original SHA1.



