# Clownfish Content Management System

The CMS is based on an embedded Tomcat Server. The database is based on MySQL.

### Requirements:
1. JAVA 1.8+
2. mySQL 5.5+
3. libsapjco3.so (Linux) in /usr/lib or libsapjco.dll (Windows) in Windows/system32

### Default settings:
1. Embedded Tomcat (default port 9000 can be specified as commandline argument --server.port=xxxx)

2. mySQL settings read from application.properties in application path

Alternativly you can start Clownfish with commandline arguments:

--app.datasource.url=jdbc:mysql://localhost:3306/clownfish?zeroDateTimeBehavior=convertToNull&serverTimezone=UTC
--app.datasource.username=clownfish
--app.datasource.password=clownfish

GoTo [[Developers Guide]]