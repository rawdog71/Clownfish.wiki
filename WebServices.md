# Clownfish - webservices

Clownfish comes with several webservices. For calling a web service you have to create an API key in the backend (Webservice). You can create a key for each web service. The API key indicates, that the call of a service was authenticated by a developer. The call of a web service looks like this:

http://your-clownfish:9000/WebServiceName?apikey=YOURAPIKEY&otherparameter=otherparametervalue

**Notice:** The apikey must be URLencoded. So if your apikey has plus signs, replace them with %2b

## GetContent

Retrieves content from the Content table as JSON list.
Parameters:
* class - name of the content class
* search - list of search filters separated with $ (optinal with condition clause)

Assuming you have a class called Employees with fields email (string), name (string), phone (string). You can get the content of all the employees with the following service call:

http://your-clownfish:9000/GetContent?class=Employees

If you want to select only employees with the name Doe you can call the service as follows:

http://your-clownfish:9000/GetContent?class=Employees&search$name$doe

You can combine search filters. If you want to select employees with name Doe and the phone 123 you have to call the service as follows:

http://your-clownfish:9000/GetContent?class=Employees&search$name$doe$phone$123

The previous both examples assume that you want to find the exact search patterns and both conditions must be true. You are also able to search with special conditions. 

You can use the following conditions:
* :eq: equals - must match exactly (default condition, when not explicitly set)
* :co: contains - 
* :sw: starts with - 
* :ew: ends with -

The following service call will find every employee which name contains the pattern "doe" and phone number ends with 890:

http://your-clownfish:9000/GetContent?class=Employees&search$name$:co:doe$phone$:ew:890

Note: **Both conditions must match the search result.**

If you have defined datalists and you only want to select the content from a special list, then you have to call the service with the datalist parameter.

Assuming you have a datalist called ITEmployees then the following call will find all employees with name beginning with 'A':

http://your-clownfish:9000/GetContent?class=Employees&datalist=ITEmployees&search$name$:sw:a

Filtering with associated keywords is also possible. Assuming you have content associated with keywords, you can set a filter with the keywords parameter.
Following call will find all employees that are associated with the keywords IT and Support:

http://your-clownfish:9000/GetContent?class=Employees&keywords$IT$Support

All keywords must be associated with the content to get returned by the call.

## GetContentData

Retrieves content from the Content table as JSON data.
Parameters:
* contentid - the id of the content

This service retrieves the complete data of a content as JSON. The JSON structure consists of the content head information and the content class information. The substructure keyvals stores the key/value pairs of the content itself. And if keywords are associated with the content, the keyword substructure is the list of them.

## GetAsset

Retrieves the rawdata of an asset. It is usually used to display images in webpages or for downloading documents.

Parameters:
* file - name of the asset you want to retrieve
* mediaid - id of the asset you want to retrieve
* dl - download flag (1 = file is for downloading / 0 = file is for display in browser = default)
* width - images will be scaled to this width
* height - images will be scaled to this height

Assuming you have an asset with the mediaid 30 that is an image you call the service as:

http://your-clownfish:9000/GetAsset?mediaid=30

The image will be displayed in the browser.

If you want to download this asset with the download dialog, you have to use the parameter dl set to 1.

http://your-clownfish:9000/GetAsset?mediaid=30&dl=1

Assuming you want to display an image with a different size, you have to set the parameter width or height. If you leave one of this parameters empty then the image is scaled proportionally.

http://your-clownfish:9000/GetAsset?mediaid=30&width=500

As side effect the scaled image will be stored in the cache folder of the Clownfish server. The next time this image is retrieved, it will be read from the cache folder instead of being scaled again. This improves performance.

## GetFilteredAssets

This service retrieves assets in asset libraries with optional keyword filtering. The output is a JSON list.

Parameters:
* assetlibrary - name of the asset library which stores your assets
* keywords - optional keyword list separated with $

Assuming you have an asset library with the name HolidayPictures then you can call this service as
 
http://your-clownfish:9000/GetFilteredAssets?assetlibrary=HolidayPictures

All your assets in this library will be listed in the JSON output.

Assuming you also have associated assets with keywords like Mexico, Spain, Germany then you can filter the output with the following call:

http://your-clownfish:9000/GetFilteredAssets?assetlibrary=HolidayPictures&keywords$Mexico$Germany

The output list will show you all assets associated with Mexico **or** Germany.

When leaving the assetlibrary parameter blank and only setting the keywords parameters, then all assets with the associated keywords are shown.

## GetAssetData

Retrieves the metadata as JSON of an asset.

Parameters:
* file - name of the asset you want to retrieve the metadata
* mediaid - id of the asset you want to retrieve the metadata

If keywords are associated with the asset, they are also retrived as a list.

## GetAssetPreview

Retrieves a preview image of an asset.

Parameters:
* file - name of the asset you want to retrieve the preview image
* mediaid - id of the asset you want to retrieve the preview image

If the asset is an image itself, then the image is rendered to the browser. If it is an other document type, then an icon is rendered to the browser.

## GetSearchHistory

This service retrieves a list of search expressions, that have been searched in the past.

Parameters:
* expression - the algorithm searches for the expressions beginning with this parameter
* maxentry - the maximum list size (default is 25)

The following call will give you a list of all search expressions starting with 's' with a list limit of 100:

http://your-clownfish:9000/GetSearchHistory?expression=s&maxentry=100