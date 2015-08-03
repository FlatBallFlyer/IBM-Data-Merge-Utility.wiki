If you are looking to stand up a quick demo server, there is an install script for RHEL 7, available from the release page. This script is designed to install all prerequisites and the IDMU application on a RHEL 7 server.

Run install.pl -i for an interactive install, or install.pl -q to accept all defaults

Download the following files and place them in a directory accessible to your new server. 
Note: You can probably use more recent versions with the script, these file names are just the defaults.

Copy these files to your install source directory: Default is /mnt/hgfs/iso
  - idmu-war-vXX.war from the release page NOTE: Rename to ROOT.war
  - If you are installing the IDMU Test Database
    - TESTDB.sql From the release page 
  - If you are installing Java 1.8
    - jdk-8u45-linux-x64.rpm 
      - see http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
  - If you are installing tomcat 
    - apache-tomcat-7.0.62.tar.gz 
      - wget http://www.trieuvan.com/apache/tomcat/tomcat-7/v7.0.62/bin/apache-tomcat-7.0.62.tar.gz
  - If you are installing MySql 
    - mysql-connector-java-5.1.34.tar.gz 
      - wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.34.tar.gz
  - If you need to mount an ISO images for yum repository (to install MySql)
    - RHEL-7.0-20140507.0-Server-x86_64-dvd1.iso 