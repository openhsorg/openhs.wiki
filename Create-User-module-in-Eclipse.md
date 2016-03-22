1. In Eclipse select **File/New/Other** menu
2. In dialogue please select **Plug-in Project** and click **Next**
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Create_Plug_In.PNG)
3. Enter **Project name** following OpenHS naming convention. Uncheck **Use default location** and enter **Location** to your folder. Please use the last level of folder structure with the same name as the module. Click **Next**.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/New_Plug_In_Project.PNG)
4. Uncheck **Generate an activator..** and click **Finish**.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/New_Plug_In_Project2.PNG)
5. Right click on project in the **Project Explorer** and select **New/Class**. 
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/ClassTest2.PNG)
6. Enter the name of the Class and click **Finish**.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/JavaClass.PNG)
7. In class create two methods **activate** and **deactivate** and some print out inside first one.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/ClassTest2.PNG)
8. Right click on **project name** in Project Explorer and select **New/Folder**.
9. In dialogue enter to **Folder name** field **OSGI-INF**, make sure you have selected your actual project and click **Finish**.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/NewFolder.PNG)
10. New **OSGI-INF** has been created. Right click on that and select **New/Other** and in the dialogue please select **Component Definition** and click **Next**. 
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Component_def_wizard.PNG)
11. In **Component Definition** dialogue click **Browse...** button and to the **Select entries** of the new dialogue write the name of your class you've created in step 5 & 6. Then **OK** and **Finish** in wizard dialogue.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Component_def_class.PNG)
12. Double click on **component.xml** under **OSGI-INF** and go to tab **Service**. Here click on **Add...** in **Provided Services** section and in next dialogue select your class.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Services.PNG)
13. Go to tab **Overview** and fill **Activate** and **Deactivate** fields with the names of methods done in step #7. Then check in field **This component is immediately activated**. Then save the file **component.xml**.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Overview.PNG)
14. In menu select **Run/Run Configurations** and check in your component in tab **Bundles** under **Workspace** section. Please check if the rest of needed OpenHS components is also checked in. Then click **Apply** and **Run**. 
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/RunConfig.PNG)
15. You can see your print from **activate** method of your module.
![New Class](https://github.com/openhsorg/openhs/blob/commons/documents/images/Console.PNG)
 