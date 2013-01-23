Azkaban2 is fairly easy to set up, although has more moving pieces than its predecessor. There are three servers that need to be setup:
* **MySQL instance** - Azkaban uses MySQL to store projects and executions
* **Azkaban Web Server** - Azkaban Web Server is a Jetty server which acts as the controller as well as the web interface
* **Azkaban Executor Server** - Azkaban Executor Server executes submitted workflow.

## Setting up the DB
Currently, Azkaban2 only uses MySQL as its data store. Installation of MySQL DB is not covered in this guide. 
Download the azkaban-sql-script tar. Contained in this archive are table creation scripts.