1. Clone OpenHS Git repository. Press **Clone a Git repository** and in **Clone Git repository** dialogue enter URI (OpenHS github repo) and **User** and **Password** and press **Next**

![Dialogue1](images/git1.png)

2. In next dialogue check in a branche and press **Next** - Note that master is the latest greatest one.

![Dialogue2](images/git2.png)

3. In next dialogue select **Directory** and check **Import all existing project...** ad press **Finish**

![Dialogue3](images/git3.png)

4. From menu select **File/Import** and in dialogue select **Plug-Ins and Fragments** and click **Next**

![Import](images/ImportPluginsFragments.png)

5. In dialogue click **Browse** and navigate to **../openhs/modules/lib** and then click **Next**

![Import](images/ImportPluginsFragments2.png)

6. In dialogue click **Add All->** and then **Finish**

![Import](images/ImportPluginsFragments3.png)

7. **Now you can see no Error in projects**

8. Copy **openhs** folder from **openhs/modules/org.openhs.core.cfg/openhs/** to your home folder.  On Linux you then have somethink like **/home/user1/openhs/**.

8. Select in menu **Run/Run Configurations..**. On left unwrap **OSGi Framework** item and select **OpenHS_NoComm** or whatever config you need. In the list of bundles you can check these you want to run and click button **Apply** and **Run**.

![Import](images/RunConfiguration.png)

9. Open your web browser ant type **http://localhost:7070/openhs**. You should see admin page of OpenHS.

![AdminPage](images/AdminPage.png?raw=true)
