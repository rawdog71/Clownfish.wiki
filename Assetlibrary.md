# Clownfish - assetlibrary

AssetLibraries are an easy way to group content of common assets in separate libraries. For example you have several assets of holiday images, you are able to group these assets in a library called _HolidayImages_.

Use the **assetlibraries** page to create a new library. Fill in the library name. click the **New** button to create the assetlibrary. It will appear in the table where you can select it. Then you are able to select the [[asset]]s in the assetlist. That's it.

Assuming you have created this library with several images you can use the follwing code to render these images to the output:

```javascript
<#if sitecontent.AssetLibrary.HolidayImages?has_content>
  <#list sitecontent.AssetLibrary.HolidayImages as image>
    <img src="GetAssetPreview?mediaid=${image.id}&width=200" alt="${image.name}" title="${image.name}" width="200" />
  </#list>
</#if>
```

The output could be:

```html
   <img src="GetAssetPreview?mediaid=30&width=200" alt="holiday30.jpg" title="holiday30.jpg" width="200" />
   <img src="GetAssetPreview?mediaid=38&width=200" alt="holiday38.jpg" title="holiday38.jpg" width="200" />
   <img src="GetAssetPreview?mediaid=43&width=200" alt="holiday43.jpg" title="holiday43.jpg" width="200" />
   <img src="GetAssetPreview?mediaid=46&width=200" alt="holiday46.jpg" title="holiday46.jpg" width="200" />
```