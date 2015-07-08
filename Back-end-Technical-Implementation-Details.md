## Back-end
### Django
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
