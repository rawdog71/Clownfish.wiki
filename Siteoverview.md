# Clownfish - siteoverview

The siteoverview shows a sitetree of all managed sites in the Clownfish content management system.
Here you can create new sites.

Table **cf_site**

| attribute     | description  |
| ------------- | -------------|
| **name** (unique)     | Name of the javascript  |
| **templateref**       | Reference to the template that is processed |
| **parentref**         | Reference to the parent site (logical in the sitetree) |
| **stylesheetref**     | Reference to the stylesheet that can be included in the template |
| **javascriptref**     | Reference to the javascript that can be included in the template |
| **htmlcompression**   | Turns on/off htmlcompression when send to the client |
| **characterencoding** | Sets specific character encoding (UTF-8, ...) |
| **contenttype**       | Sets specific content type (HTML, XML, ...) |
| **locale**            | Sets specific language (en, de, fr, ...)  |
| **aliaspath**         | not used yet |
| **gzip**              | Turns on/off gzip compression when send to the client |
| **title**             | Title of the site, can be used as variable in the template |
| **job**               | Site is a job only. Calling it via browser will display an error message |