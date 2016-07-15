This page describes how to deploy OpenHS system from Eclipse Mars...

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