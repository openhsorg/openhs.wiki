### A. Independent deployment

1. Open Terminal and go to folder /openhs_deployment
2. Run command (be careful of JAR file version):

$ java -jar /plugins/org.eclipse.osgi_3.10.101.v20150820-1432.jar -console -Declipse.ignoreApp=true -Dosgi.noShutdown=true -Dorg.osgi.service.http.port=7070 -Dorg.eclipse.equinox.http.jetty.context.sessioninactiveinterval=0 -Xmx700m

3. Run command: osgi> ss
4. Check ACTIVE state at all modules
5. Check local address:  http://http://localhost:7070/openhs