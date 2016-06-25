Fully extensible home NAS based on Raspberry Pi and external hard disks.

## 1. List of components
| Picture  | Name |
| ------------- | ------------- |
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U1/U1_Assembly.png?raw=true" height="100">   | [U1: Raspberry PI 2](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2)|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U5/Tenda300.jpg?raw=true" height="100">   | [Tenda 300Kbps USB dongle](http://alza.cz)|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U5/ICY_BOX_IB-AC618_info_big.png?raw=true" height="100">   | [Icy box - USB 4.0 Hub](http://alza.cz)|
|  <img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U5/HDD_WD_FW890f1-06.jpg?raw=true" height="100">   | [External 3.5" HDD](http://alza.cz)|

## 2 Assemble parts
<img src="https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Units/U5/U5_Assembly.png?raw=true" height="300" align="middle">

1. Insert Raspberry into the box and plug-in pover adapter.
2. Connect OpenHS Computer Unit with TV via HDMI cable.

## 3. Software setup
This setup supposes SW prepared unit [U1: Raspberry PI 2](https://github.com/openhsorg/openhs/wiki/U1:-Raspberry-PI-2#3-software-setup)
### 3.1 Install Additional software
1. NTFS
<br><code>sudo apt-get update</code>
<br><code>sudo apt-get install ntfs-3g</code>

2. Samba
<br><code>$ sudo apt-get install samba samba-common-bin</code>

Samba contains the SMB protocol, support for the Windows naming service (WINS), and support for joining Windows workgroups. A workgroup is a group of computers on a local network that can access eachother's folders. Samba-common-bin contains a tool that you'll need to register users with Samba. 

### 3.2 Configure Software
1. Time delay for external HDD loading

 <code>$ sudo nano /boot/cmdline.txt</code>

 Add at the end on line:  rootdelay=5

2. Folders where to mount your external HDDs (example of 4th disks):

 <code>$ sudo mkdir /mnt/NAS1</code>
 <code>$ sudo chmod 775 /mnt/NAS1</code><br>
 <code>$ sudo mkdir /mnt/NAS2</code>
 <code>$ sudo chmod 775 /mnt/NAS2</code><br>
 <code>$ sudo mkdir /mnt/NAS3</code>
 <code>$ sudo chmod 775 /mnt/NAS3</code><br>
 <code>$ sudo mkdir /mnt/NAS4</code>
 <code>$ sudo chmod 775 /mnt/NAS4</code>

3. Check disks and their UUIDs

 <code>$ sudo blkid </code>

 or

 <code>$ sudo fdisk -l </code> 

 or

 <code>$ ls -l /dev/disk/by-uuid/</code>

4. Add automatic mouting

 <code>$ sudo nano /etc/fstab </code>

 At the end of the file add:

 <code>$ UUID="number" /mnt/NAS1 ntfs-3g rw,defaults 0 0 </code><br>
 <code>$ UUID="number" /mnt/NAS2 ntfs-3g rw,defaults 0 0 </code><br>
 <code>$ UUID="number" /mnt/NAS3 ntfs-3g rw,defaults 0 0 </code><br>
 <code>$ UUID="number" /mnt/NAS4 ntfs-3g rw,defaults 0 0 </code><br>

 The "number" has to be replaced with proper disk UUID. After restart you should see in folders /mnt/NASx your     external disks.

5. Configure SAMBA to provide external disks in network

 <code>$ sudo leafpad /etc/samba/smb.conf &</code>

 Find the entries for workgroup and wins support, and set them up as follows:

 workgroup = your_workgroup_name
 <br>wins support = yes

 The name of the workgroup can be anything you want, as long as it only contains alphabetical characters, and it   matches the name of the workgroup that you want to join.
 
You also need to add the following section of code to smb.conf:

[pihome]
   <br>comment= Pi Home
   <br>path=/mnt/NAS3/Data/Video
   <br>browseable=Yes
   <br>writeable=Yes
   <br>only guest=no
   <br>create mask=0777
   <br>directory mask=0777
   <br>public=no
   <br>valid users = pi

Scroll down smb.conf until you see a section called Share Definitions, and add this code there. The path should point to the drive or folder that you want to share. I've set 'only guest' and 'public' to 'no' so that Samba prompts for a password when I visit the folder that I've shared. This means that when I'm using a Windows PC, I can login to the shared folders on my Pi, and I'll have the same read/write permissions that user pi has.

Now type this command in a terminal, and enter pi's password twice:

<code>$ smbpasswd -a pi</code>

