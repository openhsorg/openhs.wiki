1. Make sure you have Java 8 SDK installed
2. Install Eclipse Mars - Java EE
3. Clone OpenHS Git repository:
  * Press **Clone a Git repository**
  * In **Clone Git repository** dialogue enter URI (OpenHS github repo) and **User** and **Password** and press **Next**<br><br>
![Dialogue1](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/git1.png) <br><br>
  * In next dialogue check in a branche and press **Next** - Note that master is the latest greatest one.<br><br> 
![Dialogue2](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/git2.png)<br><br>
  * In next dialogue select **Directory** and check **Import all existing project...** ad press **Finish**<br><br>
![Dialogue3](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/git3.png)<br><br>
4. Import Libraries
  * From menu select **File/Import**<br>
  * In dialogue select **Plug-Ins and Fragments** and click **Next**<br><br>
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/ImportPluginsFragments.png)<br><br>
  * In dialogue click **Browse** and navigate to **../openhs/modules/lib/iqrf** and then click **Next**
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/ImportPluginsFragments2.png)<br><br>
  * In dialogue click **Add All->** and then **Finish**
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/ImportPluginsFragments3.png)<br><br>
5. Repeate step #4 for folder **../openhs/modules/lib**
6. Import Launch configuration
  * From menu select **File/Import**<br>
  * In dialogue select **Launch Configurations** and click **Next**<br><br>
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/EclipseLaunchConfig.png)<br><br>
  * In dialogue select **Browse** and reffer to */modules/eclipse_config* where is Launch config file. Then in the same dialogue mark **eclipse_config** and **OpenHS_Test.launch**. Then press **Finish**. Your launch configuration has been imported and you can Run that in Eclipse.<br><br>
![import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/ImportLaunchConfiguration.png)<br><br>