# Clownfish - Lucene search engine

Clownfish uses the Lucene search engine to index your backend content. When you created a content [[class]] you could have decided to let Lucene index content of this class in the future. All text fields of that class will be indexed. This means following field types: `string`, `htmltext`, `text` and `markdown`.

Content used on a site will be found later, if you search for it. The result set of a search will consist of a sitelist. The datamodel is called `searchlist` and is a HashMap of sites. You can look on the [[datamodel]] site how to access the informations of the searchlist.

Lucene stores the index files on your Clownfish server. You have to set the index folder in the [[property]] section.
The key is named `index_folder` and the value should be a folder where Clownfish has write access.