##Quick Start
If you are installing on RHEL7 with Tomcat7 and MySql databases there are install scripts that will install the prerequisite software and deploy IDMU with or without the Testing Database and Template Database Persistence. 

##Prerequisites
Download the following files and place them in a directory accessible to your new server. 
Note: You can probably use more recent versions with the script, these file names are just the defaults.

  Copy these files to your install source directory: Default is /mnt/hgfs/iso
  - idmu-war-vXX.war from the release page NOTE: Rename to ROOT.war
  - apache-tomcat-7.0.62.tar.gz 
      - wget http://www.trieuvan.com/apache/tomcat/tomcat-7/v7.0.62/bin/apache-tomcat-7.0.62.tar.gz
  - RHEL-7.0-20140507.0-Server-x86_64-dvd1.iso (for MySql)
    - If your RHEL system does not have access to a yum repository you can mount an ISO image.

Run setup setupPrerequisites.pl -i for an interactive install, or setupPrerequisites.pl -q to accept all defaults
Note: You can probably use more recent versions with the script, these file names are just the defaults.

##Install IDMU and Databases
Copy these files to your install source directory: Default is /mnt/hgfs/iso
  - idmu-war-vXX.war from the release page NOTE: Rename to ROOT.war

Run setup setupIDMU.pl -i for an interactive install, or setupIDMU.pl -q to accept all defaults. 
This script will
  - Remove the existing ROOT application from Tomcat/webapps 
  - Install IDMU as the ROOT application
  - Create and Load the Templates Database
  - Create and Load the Testing Database
  - Load the System and Testing templates
