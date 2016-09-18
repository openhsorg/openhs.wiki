You can run **start.sh** script in your folder with deployment, or you can do it manually this way:

### A. Independent deployment

1. Open Terminal and go to folder with your bundles - there is **/plugin** sub-folder.
2. Run command (be careful of JAR file version):

<code>
$ java -jar plugins/org.eclipse.osgi_3.10.102.v20160118-1700.jar -console -Declipse.ignoreApp=true -Dosgi.noShutdown=true -Dorg.osgi.service.http.port=7070 -Dorg.eclipse.equinox.http.jetty.context.sessioninactiveinterval=0 -Xmx700m
</code>

3. Run command: osgi> ss
4. Check ACTIVE state at all modules
5. In your browser check local address:  **http://localhost:7070/openhs**