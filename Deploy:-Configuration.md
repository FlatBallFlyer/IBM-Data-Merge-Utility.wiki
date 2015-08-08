# Configuration Options
Once initial deployment of the WAR file and databases have been completed you can perform the following optional configuration steps:
##Loading template collections
  - System Tempalte packages are located in ${TOMCAT_DIR}/webapps/ROOT/WEB-INF/templates/packages
    - Load the full set of System templates
      - curl --upload system.json http://localhost:8080/idmu/templatePackage
    - Load the JDBC Testing Templates
      - curl --upload test.json http://localhost:8080/idmu/templatePackage

##Create the Template and Test JDBC Databases
  - Database Scripts are located in ${TOMCAT_DIR}/webapps/ROOT/WEB-INF/database folder
    - IDMU.v3.[type]_TEMPLATE.sql is the Template Database
    - IDMU.v3.[type]_TEST.sql creates and loads the testing database
  - Configure JDBC Data Sources in the databasePools.properties file
    - see ${TOMCAT_DIR}/webapps/ROOT/WEB-INF/properties/databasePools-example.properties for details

##Configure Servlet Init Parameter to enable database persistence of templates
  - Configure the servlet init parameter db-persist to yes

If you are installing on RHEL7 the setupIDMU.pl script on the release page can be used to perform these steps.