As of IDMU v3.1 the only prerequisites are:
 - Java 1.7
 - J2EE (Tested with Tomcat v1.7 and v1.8)
    - javax.servlet 3.0.1 
    - java-ee-web-api 6.0 
  - See the [Deploy: Prerequisites](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Prerequisites) for install instructions.

After the prerequisites are deployed, you can deploy the IDMU-vXXX.war file as the root application on your J2EE server. To deploy to Tomcat you should rename the idmu-war-v##.war file to ROOT.war and deploy it in one of the following ways:
 - Using the Tomcat manager application https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
 - Manually by removing the existing tomcat/webapps/ROOT folder and copying ROOT.war to tomcat/webapps and restarting tomcat.
 After deployment the url http://yourhost:port/idmu/merge should return the "Default Template" page. 

While a database is not required for IDMU you will typically connect your own data sources. You can also deploy the optional Database Persistence for Templates, and configure the JDBC Testing Templates

See the [Deploy: Configuration](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Configuration) page for details.