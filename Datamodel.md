# Clownfish data modelling

The datamodel defines how you can render provided data into the template. The basic of both templates engines is a special directive.
> Freemarker uses the ``${xyz}`` syntax

> Velocity uses the ``$xyz`` syntax

Where xyz is the internal variable that is going to be rendered into the output. Clownfish fetches content in several ways. 

**Note**: _The provided examples use the Freemarker language._

## Content in backend 
The easiest way is a content in the backend. If you have already defined a [[class]] structure in the backend, then you can add [[content]] of that class type in the backend aswell. To fetch the content data you have to link this content to a site in the siteoverview. 