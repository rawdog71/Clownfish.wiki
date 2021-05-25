# Clownfish - template

Templates are the basic of a site or even for cronjobs. They define the output for several kind of documents. It is up to you what you create (HTML, XML, JSON, Plaintext, PDF, etc.)

Two engines can be used to program the template:
1. [Freemarker](https://freemarker.apache.org/docs/index.html)
2. [Velocity](http://velocity.apache.org/engine/devel/user-guide.html)

Table **cf_template**

| attribute     | description  |
| ------------- | -------------|
| **name** (unique)   | Name of the template|
| **content**         | Source of the template|
| **scriptlanguage**  | Freemarker/Velocity/HTML  |
| **checkoutby**      | Reference of the user that checked out the template |



## Steps to define a template:
1. define name of the template
2. select template language (Freemarker/Velocity/HTML)
3. create the template (New button)
4. select the created template in the dropdownlist
5. check it out (Check out button)
6. write the code
7. save the template (Save button)
8. check it in (Check in button)
9. commit the changes - new version is generated (Commit button)

When a template is commited to the system, a version is created in the table **cf_templateversion** (content is compressed)

Freemarker templates will be processed by the Freemarker engine. The Velocity templates will be processed by the Velocity engine. HTML templates are not processed by an engine. They are delivered as plain text.

## Predefined variables
* css - includes the linked stylesheet (site) into the template
* js - includes the linked javascript (site) into the template

[Freemarker](https://freemarker.apache.org/docs/index.html) example for including the linked stylesheet:
```javascript
<style>
   ${css}
</style>
```

[Velocity](http://velocity.apache.org/engine/devel/user-guide.html) example for including the linked javascript:
```javascript
<script>
   $js
</script>
```

## Including other templates
You can include other templates with the ``[[*templatename*]]`` directive. This enables you to define templates that are used in several places like headers, navigations, footers, etc.

## Special call of HTML templates
If you are using HTML as scriptlanguage, it is possible to call the template directly via URL. For example there is a template called foo, then you can call it via ``foo.tpl``. This is usefull in AngularJS scripts when defining a component with the templateUrl.