# Clownfish - webservices

Clownfish comes with several webservices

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

The previous both examples assume that you want to find the exact search pattern. You can also search with special conditions. 

You can use the following conditions:
* :eq: equals - must match exactly (default condition, when not explicitly set)
* :co: contains - 
* :sw: starts with - 
* :ew: ends with -