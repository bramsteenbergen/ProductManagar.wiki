Welcome to the ProductManagar wiki!

Here you can learn about the inner workings of the project!

ProductManager is a simple webservice for interacting with a database via XML. Depending on the sub-URL on which a request is done, different actions can be preformed on the database like adding, updating, deleting & listing entries! ProductManager uses the [Django](https://docs.djangoproject.com/en/3.1/) framework as the backbone for the webservice.  

Django works by allowing URL patterns to be linked to a "view", which essentially is a class or function designed to generate dynamic HTML content, but it can also be adapted to generate XML content, which is what I've done in the master branch. 
