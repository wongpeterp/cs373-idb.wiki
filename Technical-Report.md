# Project Name: 8bytedining
# Group Name: Mary Had A Little Lambda

***

# Members:
* Peter Wong
* Marguerite West-Driga
* Mario Solis
* Jesus De La O
* Derek Cornelius

***

## Introduction
The intention of [8bytedining](8bytedining.me) is to provide a convenient interface with which to explore, sort, and search recipes, ingredients, and cuisines.

   The site makes use of an API from [Pearson Kitchen Manager](http://developer.pearson.com/apis/pearson-kitchen-manager) in order to acquire information about the attributes of various foods, and then constructs relationships among the three models (recipes, ingredients, and cuisines) based on those attributes.  Expanding the functionality of this site will involve creating a database for this information and implementing searching and sorting of important attributes.

This technical report discusses the various technologies and architectures used to make a dynamic and aesthetically pleasing website. 

### The Problem

With 

### Use Cases


##Design

### RESTful API

### DB models
  Within the database, we will have three models:
* Recipes
   * Attributes

     > A **recipe** will be identified by its recipe_id, which serves as the primary key.  
     Other attributes of the recipe include its name, url, cooking method, image, and a thumbnail of that image.  
     These attributes are not directly related to the other models, and will be extended to include fields 
     such as nutrition information and price per serving.
   * DB relations:

     > Each recipe belongs to a particular cuisine, identified by the ForeignKey(Cuisine), and while there
     exist multiple recipes for any given cuisine, no two cuisines apply to the same recipe.
  
* Ingredients
   * Attributes

     > An **ingredient** will be identified by its ingredient_id, and will have attributes such as 
     nutritional information, name, price per given
   * DB relations:

     > Each recipe belongs to a particular cuisine, identified by the ForeignKey(Cuisine), and while there
     exist multiple recipes for any given cuisine, no two cuisines apply to the same recipe.


* Cuisines
   * Attributes

     > A **cuisine** will be identified by its cuisine_id, and will have attributes such as 
     name,
   * DB relations:

     > Each cuisine lorem ipsum


##Tests

unit tests of the models

# Implementation Details

## Front-end:
### AngularJS
### Bootstrap

***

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

***

