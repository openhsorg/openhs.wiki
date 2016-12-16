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

9. All changes should look like this (be careful of file versions if you copy this):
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

10. Right click on project name and select **Goole->GWT Compile**. In dialogue click **Compile**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/7.png)
11. Start your plug-in in **Run Configurations**.  There is a list of necessary jetty plugins:

* From **modules/lib** in OpenHS folder (you must import these libraries):<br>
<code>org.eclipse.jetty.deploy</code><br>
<code>org.eclipse.jetty.osgi.boot</code><br>
<code>org.eclipse.jetty.webapp</code><br>
<code>org.eclipse.jetty.xml</code><br>
* From **modules** folder in OpenHS folder:<br>
<code>org.openhs.jetty.config</code><br>
This module you have to create as bundle hosting "org.eclipse.jetty.osgi.boot".
* From Eclipse install:<br>
<code>org.eclipse.jetty.continuation</code><br>
<code>org.eclipse.jetty.http</code><br>
<code>org.eclipse.jetty.io</code><br>
<code>org.eclipse.jetty.security</code><br>
<code>org.eclipse.jetty.server</code><br>
<code>org.eclipse.jetty.servlet</code><br>
<code>org.eclipse.jetty.util</code><br>

12. Start plugins and use **http://localhost:9090/greet/** address.  You should see:<br><br>
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/GWT_Plugin/8.png)

**Warning:** The port (9090) you can change in  **org.openhs.jetty.config** project in file **/jettyhome/jetty-http.xml** 



 