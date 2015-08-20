As of IDMU v3.1.2 the only prerequisites are:
 - Java 1.7
 - J2EE (Tested with Tomcat v1.7 and v1.8)
    - javax.servlet 3.0.1 
    - java-ee-web-api 6.0 
  - See the [Deploy: Prerequisites](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Prerequisites) for information on installing prerequisites.

After the prerequisites are deployed follow these steps.
## Create the idmu configuration directory
 - mkdir /opt/ibm/idmu
 - Note: You can use an alternate folder by specifying a j2ee context-param or system environment variable for IDMU_ROOT. If you do this you should copy the webapps/ROOT/WEB-INF/properties/idmu.properties file to $IDMU_ROOT/properties and change the values of the idmu runtime properties to match you new directory structure.

## Install the idmu war as ROOT.war 
Use one of the following techniques
 - copy idmu-warXXXX.war to $CATALINAHOME/webapps/ROOT.war 
 - Using the Tomcat manager application https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
 - Using your J2EE servers typical application deployment tools.

## Verify that IDMU is functional 
 - http://yourhost:port/idmu/merge should return "This is the default template"

## Configure Database Template Persistence (Optional)
 - Run the Template Database DDL for your database, found in /opt/ibm/idmu/database
   - i.e. for MySql run
   - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEMPLATE.sql
 - configure the idmuTemplates datasource in /opt/ibm/idmu/properties/databasePools.properties
 - If you are using a non-mysql database, ensure that your jdbc driver jar is in the tomcat path
 - reinitialize IDMU
   - curl -X POST yourhost:port/Initialize

## Load System Templates (Optional but recommended)
 - curl --upload /opt/ibm/idmu/packages/system.json yourhost:port/idmu/templatePackage
 - http://yourhost:port/idmu/status/ should return a system status page

## Load the Testing data and templates (Optional)
 - Run the testing database sql found in /opt/ibm/idmu/database
   - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEST.sql
 - Configure the testgenDB in /opt/ibm/idmu/properties/databasePools.properties
 - Load the testing templates
  - curl --upload /opt/ibm/idmu/packages/test.json yourhost:port/idmu/templatePackage
 - You can now run the JDBC Testing template
  - http://yourhost:port/idmu/merge?DragonFlyFullName=test.jdbc.
  - should return a report of "Company and Contact" information.
