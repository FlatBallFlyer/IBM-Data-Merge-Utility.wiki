# Configuration Options
Once initial deployment of the WAR file and database server have been completed you can perform the following optional configuration steps:
##Loading template collections
Template collections are json formatted files than can be loaded into the IDMU persistence using the put idmu/templatePackage rest api. From a unix command line you can use curl --upload to call this api. 
  - System Tempalte packages are located in $IDMU_ROOT/packages
    - Load the full set of System templates
      - curl --upload $IDMU_ROOT/packages/system.json http://localhost:8080/idmu/templatePackage
    - Load the JDBC Testing Templates
      - curl --upload $IDMU_ROOT/packages/test.json http://localhost:8080/idmu/templatePackage

##Configuring Runtime options
Runtime options are configured in the $IDMU_ROOT/properties/idmu.properties file.
 - See [Deploy: JDBC Testing wiki](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Testing) to installg the jdbc testing data source and templates
 - See [Deploy: JDBC Persistence](https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-JDBC-Persistence) for configuring database template persistence
