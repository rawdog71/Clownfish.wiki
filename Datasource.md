# Clownfish - datasource

Clownfish can be connected to external datasources like MySQL or MS SQLServer.
Oracle databases are also supported, but you must download the specific JDBC driver (ojdbc8.jar) from the Oracle site
https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html and integrate it to your local Maven repository.
Clownfish uses version 19.3 with JDK8 support JDBC driver.

To manually integrate it to your local Maven repository use following bash command:

`mvn install:install-file -Dfile=path/to/your/ojdbc8.jar -DgroupId=com.oracle -DartifactId=ojdbc8 -Dversion=19.3 -Dpackaging=jar`
