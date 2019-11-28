# Clownfish - datasource

Clownfish can be connected to external datasources like MySQL or MS SQLServer.
Oracle databases are also supported, but you must download the specific JDBC driver (ojdbc8.jar) from the Oracle site
https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html and integrate it to your local Maven repository.
Clownfish uses version 19.3 with JDK8 support JDBC driver.

To manually integrate it to your local Maven repository use following bash command:

`mvn install:install-file -Dfile=path/to/your/ojdbc8.jar -DgroupId=com.oracle -DartifactId=ojdbc8 -Dversion=19.3 -Dpackaging=jar`

**IMPORTANT:** check the local Maven repository that the filename is ojdbc8-19.3.jar. The version number **MUST** be included. Otherwise the build will fail.

## How to specify an external datasource

You can use external datasources by defining the appropriate access data to your database. On the Datasource tab you have to enter following entries:
* Name - Name of the datasource
* Server - Hostname or IP address of the database
* URL - Connection string to the database (e.g. jdbc:jtds:sqlserver://hostname:port/databasename)
* Port - Database port
* Database name - Name of the database
* User - User with read access or if you want to write data also with write access
* Password - Password of the user
* Driver class - JDBC driver class

The driver classes supported right now:
* MSSQL: net.sourceforge.jtds.jdbc.Driver
* Oracle: oracle.jdbc.OracleDriver
* MySQL: com.mysql.jdbc.Driver
* PostgreSQL: ...