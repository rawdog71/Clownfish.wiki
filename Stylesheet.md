# Clownfish - stylesheet

Cascading Stylesheets (CSS) can be used to define the look of an HTML site.

Table **cf_stylesheet**

| attribute     | description  |
| ------------- | -------------|
| **name** (unique) | Name of the stylesheet  |
| **content**       | Source of the stylesheet |
| **checkoutby**    | Reference of the user that checked out the stylesheet  |

Steps to define a stylesheet:
1. define name of the stylesheet
2. create the stylesheet (New button)
3. select the created stylesheet in the dropdownlist
4. check it out (Check out button)
5. write the stylesheet
6. save the stylesheet (Save button)
7. check it in (Check in button)
8. commit the changes - new version is generated (Commit button)

When a stylesheet is commited to the system, a version is created in the table **cf_stylesheetversion** (content is compressed)

A stylesheet is linked to a site using the _css_ directive.

It is also possible to call a Stylesheet directly with *.css where * is the name of the stylesheet. This makes it possible to include several styleshets from the backend in other templates.