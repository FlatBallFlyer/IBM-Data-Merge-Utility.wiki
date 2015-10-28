Look for improvements in this space, but for now here are some basic instructions for deploying IDMU to Bluemix using File System Persistence.

- Create your Bluemix web application using the Liberty profile service
- Create a user Environment Variable JAVA_OPTS with the value "-DIDMU_ROOT=/home/vcap/idmu/"
- After creating the project, follow the Server Directory deploy instructions found here: https://www.ng.bluemix.net/docs/starters/liberty/index.html#optionsforpushinglibertyapplications__ServerDirectory
- You will need to unzip the war file into your defaultServer/apps/idmu folder
- Edit the idmu.properties file found in defaultServer/apps/WEB-INF/properties file to use /home/vcap/idmu
- Copy the system.json (and any other template packages you want to use) into apps/WEB-INF/autoload
- Push the application using cf push APP -p defaultServer command