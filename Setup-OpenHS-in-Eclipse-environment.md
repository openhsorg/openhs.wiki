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
5. Similar to step #4 import library folder **../openhs/modules/lib**
6. Similar to step #4 import library folder **../openhs/modules/jetty**. There you can pick only necessary files as it's shown in the picture.
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/jetttlib.png)<br><br>
7. **Now you can see no Error in projects**
8. **Copy OPENHS home folder**<br>
Copy **openhs** folder from **openhs/modules/org.openhs.core.cfg/openhs/** to your home folder.  On Linux you then have somethink like **/home/user1/openhs/**.
9. Run Openhs
  * Select in menu **Run/Run Configurations..**
  * In left unwrap **OSGi Framework** item and select **OpenHS_Test** or whatever config you need. In the list of bundles you can check these you want to run and click button **Apply** and **Run**.<br>
![Import](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/RunConfiguration.png)<br><br>
10. Open your web browser ant type **http://localhost:7070/openhs**.
You should see admin page of OpenHS.
![AdminPage](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/AdminPage.png?raw=true)
 