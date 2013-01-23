Azkaban2 is fairly easy to set up, although has more moving pieces than its predecessor. There are three servers that need to be setup:
* **MySQL instance** - Azkaban uses MySQL to store projects and executions
* **Azkaban Web Server** - Azkaban Web Server is a Jetty server which acts as the controller as well as the web interface
* **Azkaban Executor Server** - Azkaban Executor Server executes submitted workflow.

You can download Azkaban tars from the following link: [Download Packages](Download Packages)

## Setting up the DB
Currently, Azkaban2 only uses MySQL as its data store. Installation of MySQL DB is not covered in this guide. 
1. Download the _azkaban-sql-script_ tar. Contained in this archive are table creation scripts.
2. Run the scripts on the MySQL instance to create your tables.

## Getting the JDBC Connector jar
For various licensing reasons, Azkaban does not distribute the MySQL JDBC connector jar. You can download the jar from this link: [http://www.mysql.com/downloads/connector/j/](http://www.mysql.com/downloads/connector/j/). 
This jar will be needed for both the web server and the executor server.

## Setup the Web Server
### Download and Install
1. Download the _azkaban-web-server_ tar. Extract it into your azkaban install directory.
2. Copy the jdbc jar into _./extlib_ directory. Azkaban will automatically look to this directory for external (non-distributed) jars.

In the conf dir, there should be several files:
* **azkaban.properties** - Used by azkaban for runtime paramaters
* **global.properties** - Global static parameters that will be passed to every job that is run.
* **azkaban-users.xml** - Used to add users and roles for authentication. This file is not used if the XmLUserManager is not set up to use it.

### Setting up SSL
Azkaban uses SSL socket connectors, which means a keystore will have to be available. You call follow the steps provided at this link ([http://docs.codehaus.org/display/JETTY/How+to+configure+SSL](http://docs.codehaus.org/display/JETTY/How+to+configure+SSL)) to create one.
Once a keystore file has been created, Azkaban must be given its location and password. Within _azkaban.properties_, the following properties should be overridden.
* `jetty.keystore=keystore`
* `jetty.password=password`
* `jetty.keypassword=password`
* `jetty.truststore=keystore`
* `jetty.trustpassword=password`

### Setting up the User Manager
Azkaban has authentication and authorization
