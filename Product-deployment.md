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
![New Class](https://github.com/openhsorg/openhs_documents/blob/master/wiki_images/DeployOpenHS/4.PNG)
10. Create /plugins/configuration/config.ini  with followinf content (check version numbers with yours current):

_---- config.ini ----_

_eclipse.ignoreApp=true_
_eclipse.exitOnError=false_
_osgi.noShutdown=true_
_org.osgi.service.http.port=7070_
_osgi.bundles.defaultStartLevel=4_
_osgi.bundles=./org.apache.felix.gogo.runtime_0.10.0.v201209301036.jar@start,\_
_./org.eclipse.equinox.console_1.1.100.v20141023-1406.jar@start,\_
_./org.eclipse.jetty.continuation_9.2.13.v20150730.jar@start,\_
_./org.eclipse.jetty.util_9.2.13.v20150730.jar@start,\_
_./org.eclipse.osgi.util_3.3.100.v20150423-1351.jar@start,\_
_./org.eclipse.equinox.util_1.0.500.v20130404-1337.jar@start,\_
_./org.eclipse.jetty.servlet_9.2.13.v20150730.jar@start,\_
_./org.eclipse.jetty.server_9.2.13.v20150730.jar@start,\_
_./org.eclipse.osgi.services_3.5.0.v20150519-2006.jar@start,\_
_./javax.servlet_3.1.0.v201410161800.jar@start,\_
_./org.eclipse.jetty.security_9.2.13.v20150730.jar@start,\_
_./org.eclipse.jetty.io_9.2.13.v20150730.jar@start,\_
_./org.eclipse.jetty.http_9.2.13.v20150730.jar@start,\_
_./org.eclipse.equinox.http.servlet_1.2.1.v20150828-1818.jar@start,\_
_./org.eclipse.equinox.ds_1.4.300.v20150423-1356.jar@1:start,\_
_./org.eclipse.equinox.console_1.1.100.v20141023-1406.jar@start,\_
_./org.apache.felix.gogo.command_0.10.0.v201209301215.jar@start,\_
_./org.apache.felix.gogo.shell_0.10.0.v201212101605.jar@start,\_
_./org.openhs.core.site.services_1.0.0.201602171642.jar@start,\_
_./org.openhs.core.site.data_1.0.0.201602171642.jar@start,\_
_./org.openhs.core.sensor.units_1.0.0.201602171642.jar@start,\_
_./org.openhs.core.remote.access_1.0.0.201602171642.jar@start,\_
_./org.openhs.tester_1.0.0.201602171642.jar@start,\_
_./org.eclipse.equinox.http.jetty_3.1.1.v20150818-2108.jar@start _

_---- config.ini ----_