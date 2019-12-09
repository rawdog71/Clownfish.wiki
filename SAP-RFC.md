# Clownfish - SAP RFC (remote function calls)

Clownfish can interact with SAP ERP via remote function calls to retrieve data. The connection between Clownfish and SAP is handled with the SAP Java Connector (SAP JCo) library. In order to use this you need to download the library from https://support.sap.com/en/product/connectors/jco.html. 

When running Clownfish on Windows you need the DLL and copy it to the windows/system32 folder.
When running on Linux you need the .so file and copy it to the /usr/lib folder.

In the installation folder of Clownfish you need a sapconnection.props file where you have to set the connection parameters for your SAP system.

    SAPHOST=hostname
    SAPSYSTEM=00
    SAPCLIENT=100
    SAPUSER=yoursapuser
    SAPPW=yoursappassword
    SAPLANGUAGE=de
    SAPDESTINATION=DST1

Change the values to your custom settings.
