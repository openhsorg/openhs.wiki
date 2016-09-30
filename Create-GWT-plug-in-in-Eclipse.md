1. In Eclipse select **File/New/Other** menu
2. In dialogue please select **Plug-in Project** and click **Next**
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/Create_Plug_In.PNG)
3. Enter **Project name** following OpenHS naming convention. Uncheck **Use default location** and enter **Location** to your folder. Please use the last level of folder structure with the same name as the module. Click **Next**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/New_Plug_In_Project.PNG)
4. Uncheck **Generate an activator..** and click **Finish**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/New_Plug_In_Project2.PNG)
5. Right click on project in the **Project Explorer** and select **New/Class**. Enter the **Name** of the Class and click **Finish**.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/JavaClass.PNG)
6. In class create two methods **activate** and **deactivate** and some print out inside first one.
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/ClassTest2.PNG)
7. Right click on **project name** in Project Explorer and select **New/Folder**.
8. In dialogue enter to **Folder name** field **OSGI-INF**, make sure you have selected your actual project and click **Finish**.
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
 