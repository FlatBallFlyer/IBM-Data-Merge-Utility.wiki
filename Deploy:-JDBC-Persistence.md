By default, the IDMU server will use file system persistence to store templates. You can configure IDMU to use a JDBC database for template persistence by following these steps.
##Create the JDBC Templates Databases
Run the IDMU.v3.[type]_TEMPLATE.sql script found in $IDMU_ROOT/database
  - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEMPLATE.sql

##Configure the data source
Configure idmuTemplates Data Sources in the $IDMU_ROOT/properties/databasePools.properties file
  - see the properties file for an example

##Enable Database Persistence
Edit the $IDMU_ROOT/properties/idmu.properties file and set db-persist=yes

##Load system templates
See [Deploy: Configure wiki](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Configuration) for instructions on loading system templates
