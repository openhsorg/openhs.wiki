You have to have installed GWT plugin in Eclipse - [Link...](https://developers.google.com/eclipse/docs/install-eclipse-4.6)

1. In Eclipse select **File/New/Other** menu
2. In dialogue please select **Web Application Project** and click **Next**
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/1.png)
3. Enter **Project name**, Package, path... by the picture and click **Finish**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/2.png)
4. Right click on the project name and from menu select **Configure->Convert to Plug-in Project**. In the dialogue click **Finish**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/3.png)
5. Open **MANIFEST.MF** and add to **Execution Enviroment** your version of Java.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/4.png)
6. In **Dependencies** tab import **javax.servlet** and **javax.servlet.http**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/5.png)
7. In **Runtime** tabe add **Classpath** as it is shown in the picture.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/6.png)
8. In **MANIFEST.MF** tab insert:

<code>Jetty-WarFolderPath: war</code><br>
<code>Web-ContextPath: /greet</code><br>

9. All changes should look like this (be careful of version if you copy this):

<code>Manifest-Version: 1.0</code><br>
<code>Bundle-ManifestVersion: 2</code><br>
<code>Bundle-Name: Test</code><br>
<code>Bundle-SymbolicName: org.openhs.gwt.test</code><br>
<code>Bundle-Version: 1.0.0.qualifier</code><br>
<code>Export-Package: org.openhs.gwt.test,</code><br>
<code> org.openhs.gwt.test.client,</code><br>
<code> org.openhs.gwt.test.server,</code><br>
<code> org.openhs.gwt.test.shared</code><br>
<code>Bundle-RequiredExecutionEnvironment: JavaSE-1.8</code><br>
<code>Import-Package: javax.servlet;version="3.1.0",</code><br>
<code> javax.servlet.http;version="3.1.0"</code><br>
<code>Bundle-ClassPath: war/WEB-INF/lib/gwt-servlet.jar,</code><br>
<code> .,</code><br>
<code> war/WEB-INF/lib/,</code><br>
<code> war/</code><br>
<code>Jetty-WarFolderPath: war</code><br>
<code>Web-ContextPath: /greet</code><br>

10. Right click on project name and select **Goole->GWT Compile**. In dialogue click **Finish**.

![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/NewFolder.PNG)
9. New **OSGI-INF** has been created. Right click on that and select **New/Other** and in the dialogue please select **Component Definition** and click **Next**. 
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Component_def_wizard.PNG)
10. In **Component Definition** dialogue click **Browse...** button and to the **Select entries** of the new dialogue write the name of your class you've created in step 5 & 6. Then **OK** and **Finish** in wizard dialogue. <br>
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Component_def_class.PNG)
11. Double click on **component.xml** under **OSGI-INF** and go to tab **Service**. Here click on **Add...** in **Provided Services** section and in next dialogue select your class.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Services.PNG)
12. Go to tab **Overview** and fill **Activate** and **Deactivate** fields with the names of methods done in step #7. Then check in field **This component is immediately activated**. Then save the file **component.xml**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Overview.PNG)
13. In menu select **Run/Run Configurations** and check in your component in tab **Bundles** under **Workspace** section. Please check if the rest of needed OpenHS components is also checked in. Then click **Apply** and **Run**. 
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/RunConfig.PNG)
14. You can see your print from **activate** method of your module.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Console.PNG)
 