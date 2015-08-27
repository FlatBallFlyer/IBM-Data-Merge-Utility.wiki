As of IDMU v3.1.2 the only prerequisites are:
 - Java 1.7
 - J2EE (Tested with Tomcat v1.7 and v1.8)
    - javax.servlet 3.0.1 
    - java-ee-web-api 6.0 
  - See the [Deploy: Prerequisites](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Prerequisites) for information on installing prerequisites.

After the prerequisites are deployed follow these steps.
## Create the idmu configuration directory
 - Ensure that the user running your J2EE server either has full access to, or rights to create the idmu root configuration directory. By default this is /opt/ibm/idmu
 - You can use an alternate folder by specifying a j2ee context-param or system environment variable for IDMU_ROOT. If you do this you should edit the $IDMU_ROOT/properties/idmu.properties file to match you new directory structure and re-initilize the application after it is installed. See the Admin Guide at yourhost:port/AdminGuilde.html for details.

## Install the idmu war as ROOT.war 
Use one of the following techniques
 - copy idmu-warXXXX.war to $CATALINAHOME/webapps/ROOT.war 
 - Using the Tomcat manager application https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
 - Using your J2EE servers typical application deployment tools.

## Verify that IDMU is functional 
 - visit http://yourhost:port/ to see the IDMU Home Page

## Post Installation Configuration
 - Load the system templates (and the testing and training templates if you like) by clicking the load package buttons at the bottom of the IDMU home page. 
 - See the Admin Guide (linked from the home page) for additional configuration options.
 - See [Deploy: JDBC Persistence wiki](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Persistence) to configure optional jdbc template persistence
 - See the [Deploy: JDBC Testing wiki](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Testing) to install the optional jdbc test database 
