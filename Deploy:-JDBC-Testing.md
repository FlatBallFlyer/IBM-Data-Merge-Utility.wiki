##Create the Test JDBC Databases
Run the IDMU.v3.[type]_TEST.sql script found in $IDMU_ROOT/database
  - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEST.sql

##Configure the data source
Configure testgenDB Data Sources in the $IDMU_ROOT/properties/databasePools.properties file
  - see the properties file for an example

##Load the templates
Load the jdbc testing templates
  - curl $IDMU_ROOT/packages/test.json yourhost:port/idmu/templatePackage

##Validate
Use the template editor to locate and merge the test_jdbc.report. template
