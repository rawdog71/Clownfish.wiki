# Clownfish - initialize

In order to run Clownfish CMS you have to create some basic folders in your filesystem.

Create folders for:
* Cache folder - Assets will be placed in this folder for better performance (images will be scaled)
* Media folder - Assets will be placed here in the original format (no scaled images)
* Static folder - Generated static sites will be stored in this folder for better performance
* Index folder - The lucence index files will be stored in this folder
* Icon folder - Special icons can be placed here

After creating your local folders you have to change the entries in your sql-bootstrap.sql file. This is in the clownfish folder. Edit the entries in the properties section to your created path names.

````
...
('folder_cache', 'your_cache_folder', 1),
('folder_media', 'your_media_folder', 1),
('folder_static', 'your_static_folder', 1),
('folder_index', 'your_index_folder', 1),
('folder_icon', 'your_icon_folder', 1),
...
````

The sql-bootstrap.sql file is now ready to get executed in the [[MySQL-Database]].