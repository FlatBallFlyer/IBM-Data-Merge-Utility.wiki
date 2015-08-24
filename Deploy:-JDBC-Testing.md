##Create the Test JDBC Databases
Run the IDMU.v3.[type]_TEST.sql script found in $IDMU_ROOT/database
  - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEST.sql

##Configure the data source
Configure testgenDB Data Sources in the $IDMU_ROOT/properties/databasePools.properties file
  - see the properties file for an example

##Load the templates
Load the jdbc testing templates using the Testing Template button in the Load Template Packages section of the IDMU Home Page. 

##Validate
Use the template editor to locate and merge the test_jdbc.report. template
