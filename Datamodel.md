# Clownfish - datamodel

The datamodel defines how you can render provided data into the template. The basic of both templates engines is a special directive.
> Freemarker uses the ``${xyz}`` syntax

> Velocity uses the ``$xyz`` syntax

Where xyz is the internal variable that is going to be rendered into the output. Clownfish fetches content in several ways. 

**Note**: _The provided examples use the Freemarker language._

## Metainformation

Metainformation of a site is provided by the `metainfo` structure.

|   name        |   description   |
|---------------|-----------------|
|   title       | site title      |
|   name        | site name       |
|   description | site description |
|   encoding    | site encoding   |
|   contenttype | site contenttype |
|   locale      | site language info |
|   alias       | alias path of the site |

Assuming you have a site with the name _homepage_ and the title _Homepage of foo_ you can render the meta info as follows:

```javascript
   <title>${metainfo.title}</title>
   ...
   <div>Name of the site: ${metainfo.name}</div>
```

The output will be:

```html
   <title>Homepage of foo</title>
   ...
   <div>Name of the site: homepage</div>
```

## Content in backend 
The easiest way is a content in the backend. If you have already defined a [[class]] structure in the backend, then you can add [[content]] of that class type in the backend aswell. To fetch the content data you have to link this content to a site in the [[siteoverview]]. 

Every content that is stored in the backend is accessed by the `sitecontent` structure.

### Simple content

Assuming you have created a site _User_ and you have connected the content _User1_ to this site. To display the username of the content in the template use following directive:

```javascript
<#if sitecontent.User1.name?has_content>
Name: ${sitecontent.User1.name}
<#/if>
```

When the _name_ field of _User1_ is **Harry** the template would render 

```html
Name: Harry
```

### Datalists

You can also define datalists with content of common classes. Then you are able to iterate over those lists and render the content to the output. Assuming you have created a [[datalist]] called _Staff_ and you have a [site](siteoverview) called _homepage_ you have to select this datalist in the [[siteoverview]]. The following code shows how to render the list in a [[template]]:

```javascript
<#if sitecontent.Staff?has_content>
   <#assign staff = sitecontent.Staff?values>
   <#list staff?sort_by("name") as member>
      <div>${member.name}</div>
   </#list>
</#if>
```

The output could be:

```html
   <div>Harry</div>
   <div>Sally</div>
```

### GET/POST Parameters

You are able to work with the GET/POST parameters in the datamodel aswell. The structure name is `parameter`. Assuming you have called a site with a GET parameter like `homepage?foo=bar` then you can render this data like this:

```javascript
<#if parameter.foo?has_content>
Foo is ${parameter.foo}
</#if>
```

The output looks like:

```html
Foo is bar
```

## Search results

With the [[Lucene]] search engine, you are able to fetch search results in a special way. You call the the result page with the URL `http://localhost:9000/search/query` where `query` is the search phrase. Internally the Lucene search engine retrieves a list of sites, where the searched content is used. This list is represented in the datamodel called `searchlist`. The search result page `searchresult` is being rendered and shown.

The `searchlist` is a HashMap of the found sites. You can access the fields via following example code:

```Java
<#if searchlist?has_content>
  <#list searchlist?keys as searchitem>
    <div>
      ${searchlist[searchitem].id} 
    </div>
    <div>
      ${searchlist[searchitem].name} 
    </div>
	<div>
      ${searchlist[searchitem].title} 
    </div>
	<div>
      ${searchlist[searchitem].description} 
    </div>
    <hr>
  </#list>
<#else>
  No result
</#if>
```

You can customize the `searchresult` template to fit your needs.