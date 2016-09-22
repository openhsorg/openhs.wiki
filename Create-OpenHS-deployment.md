This page describes how to deploy OpenHS system in Eclipse...

1. Create **Fragment Projects** in **File/New/Other**.  
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/1.png)

2. Type any name of project and then **Next**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/11.png)

3. Select **Initialize from a launch configuration** and click **Finish**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/17.png)

4. Select **feature.xml** and go to **Dependencies** tab and click **Compute** for looking up dependencies.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/13.PNG)

5. Save file.

6. Go to **Overview** tab and click **Export Wizard**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/14.PNG)

7. In dialogue tab **Destination** select **Directory** that could be any folder where you want to have bundles.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/15.PNG)

8. In dialogue tab **Option** check **Package as..**, then **Qualifier replacement..** to value **test_product**, then **Allow for..** and **Use class files..**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/16.PNG)

9. Then click **Finish**.

10. Right click on **deployer** project and select **Run As -> Java Application**

11. Right click on **deployer** project and select **Run As -> Run Configuration** and select **Deployer** in left menu under **Java Application**.  In **Program Arguments** enter path to deployed folder **/plugins** and click **Apply** and **Run**. This program creates config files.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/18.png)

11. [How to run deployment is there.](https://github.com/openhsorg/openhs/wiki/How-to-run-deployment)