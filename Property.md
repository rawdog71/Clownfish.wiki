# Clownfish - property

Properties are system variables, that are used for the render process or other tasks in the background, like sending of emails or defining the folders for storing the media assets or even to switch on or off features.

Table **cf_property**

| attribute     | description  |
| ------------- | -------------|
| hashkey       | Unique key   |
| value         | Value of the key |
| nodelete      | flag, that indicates, if a property must not be deleted |

Steps to define a property:
1. On the property page insert unique key name
2. Insert the value to this key
3. Click the **New** button

There are predifined properties in the bootstrap script of the Clownfish database that must not be deleted. They are important for the Clownfish system to run. These properties have the _nodelete_ flag set to true.

| property key     | description  |
| ---------------- | -------------|
| cache_folder     | folder of the asset caches |
| html_compression | default value for HTML compression (on/off) |
| html_gzip        | default value for HTML gzip (on/off) |
| index_folder     | folder of the Lucene index files |
| mail_password    | SMTP mail password |
| mail_sendfrom    | SMTP sendfrom |
| mail_smtp_host   | SMTP mail host |
| mail_transport_protocol | SMTP transport protocoll |
| mail_user        | SMTP user |
| media_folder     | folder of the assets |
| response_characterencoding | default character encoding of the response |
| response_contenttype | default content type of the response |
| response_locale  | default language locale of the response |
| sap_support      | default value of the SAP support (true/false) |
| static_folder    | folder of the generated static sites |
| root_site        | name of the default root "/" site in the cf_site table |
| error_site       | name of the default error "/error" site in the cf_site table |
| search_site      | name of the default search "/search" site in the cf_site table |
| lucene_searchlimit | number of the search results (when not set default is 10) |

You can use these properties in templates with the _property_ directive. Assuming you have defined a property called _admin_email_ with the value _info@clownfish.io_, you can use the following code:

```javascript
<a href="mailto:${property.admin_email}">Send mail to admin</a>
```

Rendered code

```javascript
<a href="mailto:info@clownfish.io">Send mail to admin</a>
```
