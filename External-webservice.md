## Using external webservices in templates

To use external webservices in your templates you have to call a special Clownfish API method. This is useful for getting JSON data into a template and rendering it directly ino the page.

Depending on the JSON result you have two possibilities to call the service.

The API method for the call with result Map (the JSON result starts with a '{'): 

``
public Map callServiceMap(String webserviceurl, int cachetime_in_seconds)
``

The API method for the call with result List of Map (the JSON result starts with a '['): 

``
public List callServiceList(String webserviceurl, int cachetime_in_seconds)
``


The webserviceurl is the external webservice that deliveres a JSON. The cachetime_in_seconds parameter specifies the time in seconds which the data will be stored in a cache before a new call to the external webservice is made. This is useful if you do not want the external web service to be called too often in a given period of time. The very first call of the service fetches the data and stores it in a cache with the timestamp now + cachetime_in_seconds. The next call of the service first checks the timestamp. Is the call time smaller than the timestamp the data is fetched from the cache. Otherwise the external webservice is called and new data will be stored in the cache.
The result of the call is a Map or a List. It can be easily rendered to the output.  


Here is an example for receiving the data from the FreeToGame API https://www.freetogame.com/api/games?platform=pc. The result for this webservice call is a List of Map.

The result looks like this:
````
[
{"id":1,
"title":"Dauntless",
"thumbnail":"https:\/\/www.freetogame.com\/g\/1\/thumbnail.jpg",
"short_description":"A free-to-play, co-op action RPG with gameplay similar to Monster Hunter.",
"game_url":"https:\/\/www.freetogame.com\/open\/dauntless",
"genre":"MMORPG",
"platform":"PC (Windows)",
"publisher":"Phoenix Labs",
"developer":"Phoenix Labs, Iron Galaxy",
"release_date":"2019-05-21",
"freetogame_profile_url":"https:\/\/www.freetogame.com\/dauntless"},
{"id":2,
"title":"World of Tanks",
"thumbnail":"https:\/\/www.freetogame.com\/g\/2\/thumbnail.jpg",
"short_description":"If you like blowing up tanks, with a quick and intense game style you will love this game!",
"game_url":"https:\/\/www.freetogame.com\/open\/world-of-tanks",
"genre":"Shooter","platform":"PC (Windows)",
"publisher":"Wargaming",
"developer":"Wargaming",
"release_date":"2011-04-12",
"freetogame_profile_url":"https:\/\/www.freetogame.com\/world-of-tanks"},
...
]
````

A template could look like this:

````
<#assign result = webserviceBean.callServiceList("https://www.freetogame.com/api/games?platform=pc", 300)>
<#if (result?has_content)>
<table id="expresstable" class="table table-striped table-hover">
   <thead class="thead-dark">
     <tr>
    	<th scope="col">TITLE</th>
    	<th scope="col">Description</th>
        <th scope="col">URL</th>
        <th scope="col">Genre</th>
     </tr>
   </thead>
   <tbody id="expressbody">
   <#list result as content>
     <tr>
    	<th scope="row">${content.title}</th>
    	<td>${content.short_description}</td>
        <td>${content.game_url}</td>
        <td>${content.genre}</td>
    </tr>
   </#list>
   </tbody>
</table>
</#if>
````


