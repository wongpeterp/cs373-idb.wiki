## Back-end
### Django

For the support of the backend we utilized Django, the open source application framework.  As Django’s foundations lay on the premise of creating a complex and supporting dynamic website, our team used the tool’s capabilities to support our site. As Django will be used in the coming weeks to facilitate the creation of relations in our database, the tool was used in this iteration to support the models, views, and URLs of the application. 

In terms of facilitating our models (recipes, ingredients, and cuisines) Django provided a convenient way to set the models and their attributes in Models.py.  Although our team’s intention is to use the models with PostgreSQL to facilitate database management, the Django models provided a centralized location to plan and develop our design. 

Furthermore, Django during this iteration was used to facilitate and support the individual webpages. As the framework supports centralized locations on how to handle individual pages, the application could be structured around a particular configuration. The design of the site and application focused on hosting the URLs with urls.py, the views in views.py, the static content (JavaScript, CSS, and images) in the static directory of the application, and the individual pages in the templates folder.  With providing such an easily generated and structured framework, running the application though the configuration of the settings.py file locally and on the virtual machine was simple and effective. 
 
For continuing on this web application, our focus on using Django will continue. As the addition of regular expressions were implemented for serving URLs and views more effectively and the structure for our database facilitated off of our models, Django played a greater role in the site now that more development has occurred. As the database models were able to query a postgresql database, Django provided a simple method/framework for facilitating our site. The continuing functionality of our site will be served by Django.  

### The webserver: Nginx
   Since our django application sends data to port 8000, and we could not send data to port 80 due to permissions configurations for low-numbered well-known ports. I set up an Nginx webserver as an intermediary between the GET requests on our webpage to our Rackspace server.
   In /etc/nginx/sites-enabled/default, I changed the configuration such that Nginx would listen on port 80 and reroute the GET requests and other data to port 8000, where our django app was running.  This way, we eliminated the need to append the port number 8000 to the url just too access our webpage.

### Rackspace
   In order to connect the domain name 8bytedining.me to the Rackspace server, the Networking -> Cloud DNS settings were changed: the nameserver aliases were:

    dns1.stabletransit.com
    dns2.stabletransit.com
Additionally, we connected the IP address of our server to the domain name, which can be verified with the `dig` command.

## Database
###
   The database will be implemented using SQLAlchemy and MySQL. It will contain three main tables that include Recipes, Ingredients, and Cuisines. The Recipes table will contain the following attributes name, recipe_id, url, directions, nutritionalInfo, Cuisine, Ingredients and image. The ingredients table will contain the following attributes name, recipe_count, ingredients_id, cuisines, and recipes. The Cuisine table will contain the following attributes name, cusine_id, url, recipe_count, ingredients, and recipes. The following relationships will exist within the tables recipes have a one to many relationship with ingredients, ingredients have a many to many relationship to cuisine, and Cuisine have a one to many relationship with recipes. For the scope of project 3 the SQL database has not been implemented yet but the basic framework will look in a similar manner to the specified here. The data for the database will be obtained by parsing a json file obtained from the Pearson Kitchen Manager API.
***
