IDMU is a standard J2EE application with no container specific dependencies. The pre-requisits for IDMU v3.0 are:
 - Java 1.8
 - J2EE 1.3 (Tested with Tomcat v1.7 and v1.8)

See https://github.com/FlatBallFlyer/IBM-Data-Merge-Utility/wiki/Deploy:-Prerequisites for details

To deploy to Tomcat you should rename the idmu-war-v##.war file to ROOT.war and deploy it in one of the following ways:
 - Using the Tomcat manager application https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
 - Manually by removing the existing tomcat/webapps/ROOT folder and copying ROOT.war to tomcat/webapps and restarting tomcat.