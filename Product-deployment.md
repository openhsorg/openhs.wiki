This page describes how to deploy OpenHS system from Eclipse Mars... for this purpose we have **openhs_deployment** project in repo.

1. Double-click **feature.xml** in browser.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/11.PNG)

2. Go to **Included Plug-ins** tab and check the list of bundles.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/12.PNG)

3. Go to **Dependencies** tab and click **Compute** for looking up dependencies.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/13.PNG)

4. Save file.

5. Go to **Overview** tab and click **Export Wizard**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/14.PNG)

6. In dialogue tab **Destination** select **Directory**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/15.PNG)

7. In dialogue tab **Option** check **Package as..**, then **Qualifier replacement..** to value **test_product**, then **Allow for..** and **Use class files..**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/16.PNG)

8. Then click **Finish**.

### Create Feature Project from scratch
1. File->New->Project...
2. In New Project window select: "Plug-in Development->Feature Project" and click "Next>"
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/NewProject.PNG)
3. Project name: openhs_deployment and click "Next>"
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/2.PNG)
4. Initialize from a launch configuration, or select a list of plug-ins.  Click "Finish"
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/3.PNG)
5. Select in browser "feature.xml" under "openhs_deployment" and double-click it. 
6. On Overview page click "Export Wizard" link
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/4.PNG)
7. In window "Deployable features" select "Destination->Directory"
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/5.PNG)
8. In window "Deployable features" select "Options" tab and let checked "Package as individual JAR archives..." and "Allow for binary cycles in target platform"
9. Click "Finish"
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/6.PNG)
10. Create /plugins/configuration/config.ini  [available there](https://github.com/openhsorg/openhs/blob/master/modules/openhs_deployment/plugins/configuration/config.ini)
11. [How to run deployment is there.](https://github.com/openhsorg/openhs/wiki/How-to-run-deployment)