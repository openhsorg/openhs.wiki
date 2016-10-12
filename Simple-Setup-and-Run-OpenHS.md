## Download and install on Linux
Open Terminal and use following commands:
```
$ wget -N https://raw.githubusercontent.com/openhsorg/openhs/master/tools/openhs_setup.sh 
$ sudo chmod +x openhs_setup.sh
$ ./openhs_setup.sh
```
These commands create "openhs" folder in home and run openhs itself.  Open web browser an enter address <code>http://localhost:7070</code>.You should see OpenHS welcome screen.

## Download and install on Raspberry
This solves [U2: OpenHS-Raspberry](https://github.com/openhsorg/openhs/wiki/U2:-OpenHS-Raspberry) unit, please follow steps inside. 

1. Run script **[openhs_setup](https://github.com/openhsorg/openhs/blob/master/tools/openhs_setup.sh)**. This creates **openhs** folder and also starts openhs.
2. Open your web browser and enter address: **http://localhost:7070/openhs** on the computer where you setup OpenHS, or **http://192.168.1.1:7070/openhs** on any other computer in your network or Internet. Please change IP address 192.168.1.1 by your actual conditions.<br>
Now you see admin page of OpenHS.
![AdminPage](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/AdminPage.png?raw=true)
3. Anytime you need to start OpenHS, please run **start.sh** script in your **openhs** folder.