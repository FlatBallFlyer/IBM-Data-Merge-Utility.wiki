By default, the IDMU server will use file system persistence to store templates. You can configure IDMU to use a JDBC database for template persistence by following these steps.
##A note on using JDBC Template Persistence
JDBC Template Persistence can simplify large scale highly available configurations, however it does impose some limitations on template size that should be considered. Most databases put a maximum column size limitation of around 4k, limiting the content of any single template. File system persistence does not implement any such limitations. If you are using database persistence in production, and using file system persistence in your development environment you may receive errors when trying to load a package based on data truncation. It may be necessary to go back and review template sizes and possibly break apart large templates into a collection of smaller sub-templates.

##Create the JDBC Templates Databases
Run the IDMU.v3.[type]_TEMPLATE.sql script found in $IDMU_ROOT/database
  - mysql --user=user --password=password < /opt/ibm/idmu/database/IDMU.v3.MYSQL_TEMPLATE.sql

##Configure the data source
Configure idmuTemplates Data Sources in the $IDMU_ROOT/properties/databasePools.properties file
  - see the properties file for an example

##Enable Database Persistence
Edit the $IDMU_ROOT/properties/idmu.properties file and set db-persist=yes

##Load system templates
You will want to deploy the system templates, using the Load Template Packages buttons at the bottom of the IDMU Home Page.