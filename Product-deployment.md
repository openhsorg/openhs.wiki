This page describes how to deploy OpenHS system from Eclipse Mars... For this purpose we have **openhs_deployment** project in repo, or you can create your new **Feature Project**.

1. Double-click **feature.xml** in browser.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/11.PNG)

2. Go to **Included Plug-ins** tab and check the list of bundles.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/12.PNG)

3. Go to **Dependencies** tab and click **Compute** for looking up dependencies.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/13.PNG)

4. Save file.

5. Go to **Overview** tab and click **Export Wizard**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/14.PNG)

6. In dialogue tab **Destination** select **Directory** that could be any folder where you want to have bundles.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/15.PNG)

7. In dialogue tab **Option** check **Package as..**, then **Qualifier replacement..** to value **test_product**, then **Allow for..** and **Use class files..**.
![Picture](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/16.PNG)

8. Then click **Finish**.

9. Copy **Configuration** folder with **config.ini** file to folder **plugins** which is placed in your folder where you exported bundles.

10. [How to run deployment is there.](https://github.com/openhsorg/openhs/wiki/How-to-run-deployment)