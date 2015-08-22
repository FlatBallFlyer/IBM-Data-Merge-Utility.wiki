# Configuration Options
Once initial deployment of the WAR file and database server have been completed you can perform the following optional configuration steps. NOTE: The system status page, as well as other error message pages will not be properly displayed until you have loaded the system templates.

##Loading template collections
Template collections are json formatted files than can be loaded into the IDMU persistence using the put idmu/templatePackage rest api. From a unix command line you can use curl --upload to call this api. 
  - System Tempalte packages are located in $IDMU_ROOT/packages
    - Load the full set of System templates
      - curl --upload $IDMU_ROOT/packages/system.json http://host:port/idmu/templatePackage
    - Load the JDBC Testing Templates
      - curl --upload $IDMU_ROOT/packages/test.json http://host:port/idmu/templatePackage

##Configuring http access to merge output
If you are using templates that generate archive output files, you will want to make the merge output folder accessible via http. This can be done in the httpd.conf file, or by creating a symbolic link from the default folder to the $IDMU_ROOT/output folder. 

##Configuring Runtime options
Runtime options are configured in the $IDMU_ROOT/properties/idmu.properties file.
 - See [Deploy: JDBC Testing wiki](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Testing) to installg the jdbc testing data source and templates
 - See [Deploy: JDBC Persistence](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Persistence) for configuring database template persistence