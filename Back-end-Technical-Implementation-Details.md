## Back-end
### Django

For the support of the backend we utilized Django, the open source application framework.  As Django’s foundations lay on the premise of creating a complex and supporting dynamic website, our team used the tool’s capabilities to support our site. As Django will be used in the coming weeks to facilitate the creation of relations in our database, the tool was used in this iteration to support the models, views, and URLs of the application. 

In terms of facilitating our models (recipes, ingredients, and cuisines) Django provided a convenient way to set the models and their attributes in Models.py.  Although our team’s intention is to use the models with PostgreSQL to facilitate database management, the Django models provided a centralized location to plan and develop our design. 

Furthermore, Django during this iteration was used to facilitate and support the individual webpages. As the framework supports centralized locations on how to handle individual pages, the application could be structured around a particular configuration. The design of the site and application focused on hosting the URLs with urls.py, the views in views.py, the static content (JavaScript, CSS, and images) in the static directory of the application, and the individual pages in the templates folder.  With providing such an easily generated and structured framework, running the application though the configuration of the settings.py file locally and on the virtual machine was simple and effective. 
 
For continuing on this web application, our focus on using Django will continue. As the addition of regular expressions were implemented for serving URLs and views more effectively and the structure for our database facilitated off of our models, Django played a greater role in the site now that more development has occurred. As the database models were able to query a postgresql database, Django provided a simple method/framework for facilitating our site. The continuing functionality of our site will be served by Django.  

 Phase III continuation: 

For this phase of the project, three new pages were implemented using Django and HTML. These pages are the Crossfit API page  (where another group's API was used to construct a page with their data), the search page (where search results are displayed for the newly implemented search function), and the unittest page, where our unit tests are run by a visitor to the website, and the results are displayed. In addition, a minor change was made to the individual cuisine and ingredient pages that now allows for up to three “sample” recipes for that ingredient to show up.

This section will address the new content in order, beginning with the Crossfit API page. This page receives its data by opening the Crossfit folks' API link and extracting the JSON on that page. The JSONs we pull are the ones containing all information about every athlete, and the ones containing all information about every instagram post. What we do is read through all the athletes and fill the data from their JSON into our own dictionary, which is then passed into the page. In addition, it checks through all the instragram posts to find the first post whose poster id matches the athlete, and passes that in too. (With this method we only pull one instagram post at maximum for each athelete, although many have several posts. We also receive zero posts for the ones who have no posts, which is a fairly common occurrence.) On the crossfit page itself, we spun up a table similar to the ones for our model pages, and dumped all of the information received in a pretty way. We also check on this page if an athlete has an instagram post, and if they don't have any, we chose not to display them (to lower the amount of data used).

On the search page, the front end is very simple. The results sent in by the python script are displayed using Django, or a standard message is displayed if no results were found. The results are split into a “and” search and an “or” search. The initial query and links to all-resulting pages are provided. For more information on how the results were generated, read the technical report section created by my partners who worked on that part.

The unit test page is the simplest addition. A command is run by Django that simply runs all of our unit tests and pipes the result back into the page. These results are stripped of fluff that we didn't want to print, and then printed on the page by directly indexing the point in the array of results that we expect the desired result to be in. We only chose to display the “.”s (or “F”s or “E”s) indicating the result of the tests, the “-”s to break the tests up visually, and the number of tests as well as the time they took. These are always elements 0-2 of the result array, after we delete the first 3 elements of the list because we don't need them.

Finally, bonus functionality was added to the cuisines and ingredients page beyond the requirements of the project. We implemented a functionality that displays up to three sample recipes for any given cuisine or ingredient (depending on if that cuisine/ingredient has three recipes to its name). These recipes are not generated on the page itself, but rather have been added to the database as an element of each ingredient or cuisine in the database generating code. As of the time of writing this, the recipes generated are not random, but rather are the three first recipes that appear, however the internal JSON is sorted – it appears to be alphabetical. We would have liked to make the recipes random, but this was deemed to be the lowest tier of priority for implementation, and as time ran 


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
