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

   We want a convenient, portable, intuitive recipe and pantry manager.  It should enable a user to search for and sort recipes based on 
   which ingredients they do and do not contain, the nutrition content of the recipes, and the cuisines to which those recipes correspond.

   This app should be a useful tool for users wishing to find recipes that fit within a variety of constraints, such as recipes that
   include what a user already has in his or her pantry or refrigerator, low-budget recipes, and recipes that fit a particular 
   type of cuisine.

### Use cases 

These use cases should serve as descriptions for the ways in which we envision users interacting with our website.
Note: The primary focus of our website and the data behind it is the recipe-search functionality, since the API we chose to use is richly populated with information on recipes, but the information on models such as ingredients is somewhat more sparse or inaccessible without extra processing.  Therefore, although we may expand the functionality of this app given more processing or outside sources, our current use cases will be highly biased toward a recipe-focused perspective.

1. Searching for a recipe within a given cuisine

2. Searching for a recipe within a given price range

3. Searching for a recipe containing an ingredient or set of ingredients

4. Viewing all recipes that belong to a particular cuisine

5. Exploring which ingredients are most common for a particular cuisine

6. Viewing the most frequently used ingredients

##Design

### RESTful API

The API was documented using Apiary, and was implemented using the Django REST framework.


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

      `name = models.CharField(max_length=500)
      recipe_id = models.CharField(max_length=500)
      url = models.CharField(max_length=500)
      directions = models.CharField(max_length= 5000, default = "")
      nutritionalInfo = models.CharField(max_length=5000, default = "")
      cuisineGivenRecipe = models.CharField(max_length=500)
      ingredients = models.ForeignKey("Ingredients", default = "")
      image = models.CharField(max_length=500)`
  
* Ingredients
   * Attributes

     > An **ingredient** will be identified by its ingredient_id, and will have attributes such as 
     nutritional information, name, price per given
   * DB relations:

     > Each ingredient belongs to a particular recipe, identified by the ForeignKey(recipe_id).
     
      `name = models.CharField(max_length=500, default="")
      recipe_count = models.IntegerField(default=0)`


* Cuisines
   * Attributes

     > A **cuisine** will be identified by its cuisine_id, and will have attributes such as 
     name,
   * DB relations:

         `name = models.CharField(max_length=500)
         cuisine_id = models.CharField(max_length=500)
         url = models.CharField(max_length=500)
         recipe_count = models.IntegerField(default=0)
         ingredients = models.ForeignKey('Ingredients', default = "")
         recipes = models.ForeignKey("Recipes", default = "")`


##Tests

unit tests of the models

   `def test_recipes_model1(self):
       Recipes.objects.create(name= 'Irish Soda Bread', recipe_id = 'Irish Soda Bread', url ="https://api.pearson.com/kitchen-manager/v1/recipes/irish-soda-bread", directions = 'Soak the currants in the whiskey until plump, at least 1 hour. Sift the dry ingredients together. Stir in the currants and whiskey. Stir in the buttermilk, making a stiff batter. Spread the batter in a greased 8-inch (20-centimeter) round cake pan. Bake at 350°F (180°C) until well browned and firm, approximately 30 minutes.', nutritionalInfo =""  , cuisineGivenRecipe = "British Isles", ingredients ="salt"  )
       recipe_get = Recipes.objects.get(name= "Irish Soda Bread")
       self.assertEqual(recipe_get.name, "Irish Soda Bread")
       self.assertEqual(recipe_get.url, "https://api.pearson.com/kitchen-manager/v1/recipes/irish-soda-bread")
       self.assertEqual(recipe_get.directions, 'Soak the currants in the whiskey until plump, at least 1 hour. Sift the dry ingredients together. Stir in the currants and whiskey. Stir in the buttermilk, making a stiff batter. Spread the batter in a greased 8-inch (20-centimeter) round cake pan. Bake at 350°F (180°C) until well browned and firm, approximately 30 minutes.')
       self.assertEqual(recipe_get.nutritionalInfo, "")
       self.assertEqual(recipe_get.cuisineGivenRecipe, "British Isles")
       self.assertEqual(recipe_get.ingredients, "salt")`

   `def test_recipes_model2(self):
       Recipes.objects.create(name= "Almond Cream", recipe_id = "Almond Cream", url ="https://api.pearson.com/kitchen-manager/v1/recipes/almond-cream", directions = "Cream the butter and sugar. Slowly add the eggs, scraping down the bowl as necessary. Stir the flour and almonds together, then add to the butter mixture. Blend until no lumps re-main. Almond cream may be stored under refrigeration for up to 3 weeks. ", nutritionalInfo =""  , cuisineGivenRecipe = "French", ingredients ="eggs"  )
       recipe_get = Recipes.objects.get(name= "Almond Cream")
       self.assertEqual(recipe_get.name, "Almond Cream")
       self.assertEqual(recipe_get.url, "https://api.pearson.com/kitchen-manager/v1/recipes/almond-cream")
       self.assertEqual(recipe_get.directions, "Cream the butter and sugar. Slowly add the eggs, scraping down the bowl as necessary. Stir the flour and almonds together, then add to the butter mixture. Blend until no lumps re-main. Almond cream may be stored under refrigeration for up to 3 weeks. ")
       self.assertEqual(recipe_get.nutritionalInfo, "")
       self.assertEqual(recipe_get.cuisineGivenRecipe, "French")
       self.assertEqual(recipe_get.ingredients, "eggs")`

   `def test_recipes_model3(self):
            Recipes.objects.create(name= 'Irish Soda Bread', recipe_id = 'Irish Soda Bread', url ="https://api.pearson.com/kitchen-manager/v1/recipes/irish-soda-bread", directions = 'Soak the currants in the whiskey until plump, at least 1 hour. Sift the dry ingredients together. Stir in the currants and whiskey. Stir in the buttermilk, making a stiff batter. Spread the batter in a greased 8-inch (20-centimeter) round cake pan. Bake at 350°F (180°C) until well browned and firm, approximately 30 minutes.', nutritionalInfo =""  , cuisineGivenRecipe = "British Isles", ingredients ="salt"  )
       recipe_get = Recipes.objects.get(name= "Irish Soda Bread")
       self.assertEqual(recipe_get.name, "Irish Soda Bread")
       self.assertEqual(recipe_get.url, "https://api.pearson.com/kitchen-manager/v1/recipes/irish-soda-bread")
       self.assertEqual(recipe_get.directions, 'Soak the currants in the whiskey until plump, at least 1 hour. Sift the dry ingredients together. Stir in the currants and whiskey. Stir in the buttermilk, making a stiff batter. Spread the batter in a greased 8-inch (20-centimeter) round cake pan. Bake at 350°F (180°C) until well browned and firm, approximately 30 minutes.')
       self.assertEqual(recipe_get.nutritionalInfo, "")
       self.assertEqual(recipe_get.cuisineGivenRecipe, "British Isles")
       self.assertEqual(recipe_get.ingredients, "salt")`
    

`def test_cuisine_model1(self):
        Cuisine.objects.create(name="French", cuisine_id="french", url="https://api.pearson.com/kitchen-manager/v1/cuisines/french", recipes="", ingredients="", recipe_count=158)`

        `self.assertEqual(cuisine_get.name,"French")
        self.assertEqual(cuisine_get.cuisine_id,"french")
        self.assertEqual(cuisine_get.url,"https://api.pearson.com/kitchen-manager/v1/cuisines/french")
        self.assertEqual(cuisine_get.recipes,"")
        self.assertEqual(cuisine_get.ingredients,"")
        self.assertEqual(cuisine_get.recipe_count,158)` 


    `def test_cuisine_model2(self):
        Cuisine.objects.create(name="Italian", cuisine_id="italian", url="https://api.pearson.com/kitchen-manager/v1/cuisines/italian", recipes="", ingredients="", recipe_count=17) 
        self.assertEqual(cuisine_get.name,"Italian")
        self.assertEqual(cuisine_get.cuisine_id,"italian")
        self.assertEqual(cuisine_get.url,"https://api.pearson.com/kitchen-manager/v1/cuisines/italian")
        self.assertEqual(cuisine_get.recipes,"")
        self.assertEqual(cuisine_get.ingredients,"")
        self.assertEqual(cuisine_get.recipe_count,17)`

    `def test_cuisine_model3(self):
        Cuisine.objects.create(name="Mexican", cuisine_id="mexican", url="https://api.pearson.com/kitchen-manager/v1/cuisines/mexican", recipes="", ingredients="", recipe_count=16) 
        self.assertEqual(cuisine_get.name,"Mexican")
        self.assertEqual(cuisine_get.cuisine_id,"mexican")
        self.assertEqual(cuisine_get.url,"https://api.pearson.com/kitchen-manager/v1/cuisines/mexican")
        self.assertEqual(cuisine_get.recipes,"")
        self.assertEqual(cuisine_get.ingredients,"")
        self.assertEqual(cuisine_get.recipe_count,16 )`

    `def test_cuisine_model4(self):
        Cuisine.objects.create(name="Indian", cuisine_id="indian", url="https://api.pearson.com/kitchen-manager/v1/cuisines/indian", recipes="", ingredients="", recipe_count=12) 
        self.assertEqual(cuisine_get.name,"Indian")
        self.assertEqual(cuisine_get.cuisine_id,"indian")
        self.assertEqual(cuisine_get.url,"https://api.pearson.com/kitchen-manager/v1/cuisines/indian")
        self.assertEqual(cuisine_get.recipes,"")
        self.assertEqual(cuisine_get.ingredients,"")
        self.assertEqual(cuisine_get.recipe_count,12 )`

    `def test_cuisine_model5(self):
        Cuisine.objects.create(name="American: Southern", cuisine_id="american-southern", url="https://api.pearson.com/kitchen-manager/v1/cuisines/american-southern", recipes="", ingredients="", recipe_count=9)
        self.assertEqual(cuisine_get.name,"American: Southern")
        self.assertEqual(cuisine_get.cuisine_id,"american-southern")
        self.assertEqual(cuisine_get.url,"https://api.pearson.com/kitchen-manager/v1/cuisines/american-southern")
        self.assertEqual(cuisine_get.recipes,"")
        self.assertEqual(cuisine_get.ingredients,"")
        self.assertEqual(cuisine_get.recipe_count,9)`

    `def test_ingredients_model1(self):
        Ingredient.objects.create(name="salt", recipe_count =268)
        self.assertEqual(ingredients_get.name,"salt")
        self.assertEqual(ingredients_get.recipe_count, 268)`

    `def test_ingredients_model2(self):
        Ingredient.objects.create(name="egg yolks", recipe_count =31)
        self.assertEqual(ingredients_get.name,"egg yolks")
        self.assertEqual(ingredients_get.recipe_count, 31)`

    `def test_ingredients_model3(self):
        Ingredient.objects.create(name="carrot", recipe_count =23)
        self.assertEqual(ingredients_get.name,"carrot")
        self.assertEqual(ingredients_get.recipe_count, 23)`

    `def test_ingredients_model4(self):
        Ingredient.objects.create(name="fresh thyme", recipe_count =26)
        self.assertEqual(ingredients_get.name,"fresh thyme")
        self.assertEqual(ingredients_get.recipe_count, 26)`

# Implementation Details

## Front-end:
### AngularJS
Implementation Details – AngularJS/HTML

#### Pages
   For the portion of the project involving static web pages, the pages were built in html using AngularJS functions and controllers to handle the relevant data. This data is stored in the form of .json files, which are saved in the data folder. These files are built manually from calls to the API, and stored locally. The data is accessed by the main AngularJS script, which can be found in the js folder. Within this file are several “controllers” - elements used to manage data in AngularJS. Each controller has a scope of elements, and when working in html, referencing a controller allows the webpage to use all data in the scope of that controller.

#### Controllers
   In this instance, there exists a controller for each model – recipes, cuisines, and ingredients. Each controller pulls the relevant .json file from the data directory and stores all of its data in a variable in scope. For dynamic implementation, there will be three page files – RecipeIndex.html, CuisineIndex.html, and IngredientIndex.html. However, for phase 1 of the project, dynamic implementation was not feasible, and instead a static implementation was used. For this there are 9 html files, 3 for each model, which specifically reference not only the relevant controller, but the relevant index within that controller.

#### Django/AngularJS Conflicts and Workaround
   Once inside a `<div>` that references a controller, elements in scope of that controller can be referenced within the format `{{ }}`. However, this format was incompatible with Django, which already uses that format. Therefore, all instances of `{{ }}` were replaced with `{[{ }]}`, and this configuration was set up in the main javascript file.

#### Static page generation
   For the purposes of static page generation, the json for (for example) all recipes, was specifically indexed by one recipe – the recipe that static page represented, such as “Aunt Ruthie's Pot Roast”. From here, relevant information is encoded in html in order to look nice. The only code that is not normal for html is the ng-repeat code, which allows the webpage to iterate over elements in a controller's scope. This makes iterating over other relevant models trivial.

   Finally, temporary static links were included. Eventually, every model will link to a dynamic page, however in the meantime the links seek out .html files with the same name (since no names are repeated). This leads to a lot of links, only a few of which work. It simulates end-of-project visual appearance while only supporting phase 1 functionality. These links will have to be significantly rewritten in order to support dynamic page generation.

#### Model Webpages
   This process is extremely similar for the creation of the model webpages, hence the second variable in the scope of all controllers for the relevant information used on the model page. Also included are full list pages, containing every element that has been pulled from the API for each model. This wealth of information is mostly dead links, but the pages built statically are fully functional.

For the portion of the project involving dynamic web pages, the pages were built in HTML with css implemented, and the data was accessed through Django. I will briefly digress at this point to address the use of AngularJS in our project. All of the previously-written code for AngularJS was deleted for this phase, and replaced with Django expressions (which, fortunately, are very similar syntactically to AngularJS). A discussion with the TA and other groups revealed to us that AngularJS was not actually required to complete the project, or at least this phase. The structure for using it is still in the repository, should we choose to revisit it in the future.

The data that is now displayed dynamically on the page is routed directly to the page as it loads through Django. This was the primary responsibility of some other members of the group, and I am not privy to the exact details, but the data takes on exactly the same for as it did when I accessed it using a JSON file in a static directory. Django allows for access to data sent into the page as it loads through the use of the double curly brace as an expression tag. The data always comes in under the name 'd', and all data could be dynamically accessed through shared names of fields. This means there is only one page for each type of page we display now.

The code for sending in the data takes place in foodApp/views.py, which is outside of my area of work for this project. As long as it has been sent to a page (whose url is dynamically created in food/urls.py), that page can index the data. The page is then relatively straightforward, as far as displaying the correct data goes. There are a few loops that use the curly bracket-percent tag, these should also be fairly self explanatory. The most important thing in understanding the page is understanding the underlying data and what the fields are and how they are named. Behind the scenes, we used a simple .txt template to show what the inner dictionaries should look like.

Most of the complexity in the current pages comes from the CSS, which I had a very minimal part in implementing. See Mario's documentation for more details.

### Bootstrap
All pages are now using Bootstrap for UI/UX. For the Home and About page,two separate templates were used for the styling and presentation of information.

The homepage Bootstrap template files can be found in food/foodApp/templates. This includes the basic compiled and minified CSS, JavaScript, and fonts from Bootstrap (v3.3.4) . The other files used in this template are a CSS toolkit from Font Awesome (v4.2.0), and a custom CSS file named “landing-page.css”. The template can be found at https://github.com/IronSummitMedia/startbootstrap-landing-page .The name of the homepage is "8byte_splash.html" and may also be found in food/foodApp/templates.The design itself is simplistic. The navbar from the original html file was removed for this phase, as well as the banners below the main page. The home page has 3 links (3 buttons) to the recipes model page, the ingredients model page, and the cuisines model page, respectively. The homepage has two more links at the bottom left: "Home" which links back to itself and "About", which links to the about page. The site has a good display in both desktop and mobile versions. There is some extra padding at the bottom (50px), which were purposely left there to properly display the site in smaller devices.

The about page Bootstrap template files may be found in food/foodApp/static/foodApp/about_page. This also includes the basic compiled and minified CSS, JavaScript, and fonts from Bootstrap, but for Bootstrap(v3.3.2) .The file "styles.css", in about_page/css_about, is the only other file used in this template. The actual template can be found at http://www.bootstrapzero.com/bootstrap-template/basis .The name of the about page is simply “about.html” and the file resides in food/foodApp/templates. Some elements were removed from the original html file in the template for further customization. It links back to home and also has links to the database and our API, as well as the Github repo.

There is now a responsive dropdown menu square in the top right corner in all of the pages. The dropdown menu has several fields that serve for, link to the model pages like the buttons on the home page. This menu extracted from Bootstrap template http://startbootstrap.com/template-overviews/stylish-portfolio/ . The template files are found in food/foodApp/static/foodApp.

Recipe pages(static page “recipe_page.html” found in food/foodApp/static ) uses components of an online Bootstrap template “Shield” found at http://www.bootstrapzero.com/bootstrap-template/shield  . This template uses the basic compiled and minified CSS, JavaScript, and fonts from Bootstrap (v3.3.4) as well as some customs fonts and CSS files, all of which may be found at food/foodApp/static/foodApp and contained in directory “grid”. It uses a modal for Nutritional Info. For now, the modal styling is straight from the template and pretty much unchanged for this phase.

Cuisine pages used two other templates along with the modal described above. The large bar with the modal buttons(still the same ones) was taken from http://www.blacktie.co/2014/05/solid-multipurpose-theme/ . The `<div>`’s in the template were removed, and replaced with `<div>`’s containing two modal buttons, which upon clicking, display a list of recipes found in the cuisine and all the ingredients found in recipes of that cuisine, respectively.The statistics bar was extracted from the template at http://www.blacktie.co/2013/10/kelvin-resume-theme/ was simplified to display data rather than use the Javascript for the percentage circles of the original Bootstrap template. The banner at the bottom uses CSS from the template used in Recipe pages. Sample Recipes uses stylish-portfolio.css, (in grid/assets/css), to display the three squares. The modals are still the same one being used throughout the rest of the pages. Sample Recipes will display three random recipe found in the cuisine and dynamically update with each page visit. For now, they only display the first three recipes found in each cuisine. If a cuisine has less than three recipes, the pictures will align themselves accordingly.

Ingredient pages are the same as cuisine pages, except that the bar with the modals now has three buttons, one more for nutritional info of that ingredient. The `<div>`’s were also removed and the only difference between this and the one in cuisine pages,is that the width of each modal button `<div>` was set to 33% of the total page width. This takes care of resizing in different windows sizes. 

The model pages are the same as before, except with some CSS from the Shield template. The fonts, page title, and table borders were altered with this styling. The tables in recipe_model.html and cuisine_model.html, both found in food/foodApp/templates, have 25px of padding from both left and right sides. The table, which should be small in ingredient_model has margins set to “auto” that way it is centered and on one side of the window.


## Back-end
### Django

For the support of the backend we utilized Django, the open source application framework.  As Django’s foundations lay on the premise of creating a complex and supporting dynamic website, our team used the tool’s capabilities to support our site. As Django will be used in the coming weeks to facilitate the creation of relations in our database, the tool was used in this iteration to support the models, views, and URLs of the application. 

In terms of facilitating our models (recipes, ingredients, and cuisines) Django provided a convenient way to set the models and their attributes in Models.py.  Although our team’s intention is to use the models with PostgreSQL to facilitate database management, the Django models provided a centralized location to plan and develop our design. 

Furthermore, Django during this iteration was used to facilitate and support the individual webpages. As the framework supports centralized locations on how to handle individual pages, the application could be structured around a particular configuration. The design of the site and application focused on hosting the URLs with urls.py, the views in views.py, the static content (JavaScript, CSS, and images) in the static directory of the application, and the individual pages in the templates folder.  With providing such an easily generated and structured framework, running the application though the configuration of the settings.py file locally and on the virtual machine was simple and effective. 
 
For future development on this web application, our focus on using Django will continue. As the addition of regular expressions can be implemented for serving URLs and views more effectively and the structure for our database will be facilitated off of our models; the continuing functionality of our site will be served by Django. 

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
The database now contains three main tables:
*   Recipes
*   Ingredients
*   Cuisines

The **Recipes** table will contain the following attributes:
*   name
*   recipe_id
*   url
*   directions
*   nutritionalInfo
*   Cuisine
*   Ingredients
*   image 

The **Ingredients** table will contain the following attributes:
*   name
*   recipe_count
*   ingredients_id
*   cuisines
*   recipes

The **Cuisines** table will contain the following attributes:
*   name
*   cusine_id
*   url
*   ingredients
*   recipes


   The following relationships will exist within the tables recipes have a one to many relationship with ingredients, ingredients have a many to many relationship to cuisine, and Cuisine have a one to many relationship with recipes. For the scope of project 3 the SQL database has not been implemented yet but the basic framework will look in a similar manner to the specified here. The data for the database will be obtained by parsing a json file obtained from the Pearson Kitchen Manager API.

### Implementation:
#### Setting up the database
   The database was implemented with PostgreSQL.  This required the installation of postgresql and psycopg2.

To create a table in PostgreSQL, the database must already be in place.  We created the database simply by entering "create database food_db" within postgres.
$ `psql`
allows the user to enter the postgres console and input both SQL commands, which interact with the database itself) and postgres commands, which interacts with postgres, and start with a '\'.
`\c my_database` connects the user to a particular database, which is necessary for the user to view the tables within a given database.
`\dt` shows the tables contained in the database to which the user is connected.

Several changes to the django configuration file were also necessary, primarily with respect to the PostgreSQL database.  By default, django uses sqlite3 for its database. (sqlite3 also auto-generates the database for a django app, which is why we need to explicitly create the database when using postgres.

#### Table Creation
Tables (for Recipes, Ingredients, and Cuisines) are created using Django's manage.py script, rather than directly in the postgres console. (This is technically possible, but is streamlined using the Django framework).  In order to create tables, Django references the models.py script containing the schema, and creates the corresponding (empty) tables.  This is done with the `./manage.py makemigrations foodApp` and `./manage.py migrate` commands.  The ManyToManyField is an interesting field or data type that can be used within models.py.  With this field in particular, Django constructs a new table that shows the many-to-many relations between two tables.  For example, in our app, we have recipes and ingredients, with a recipe having many ingredients and an ingredient occurring in many recipes.  Django ./manage.py migrate uses this setup to create a table for each basic model (table foodApp_ingredients and foodApp_recipes), and an additional table foodApp_recipes_ingredients that maps recipes and ingredients.
 

#### Providing initial data for the database
  The basic mechanism used to populate the database is the `./manage.py loaddata <json_file>` command.  Django can make use of json files and of yaml files, but we opted for the former due to the fact that data was already provided in a json format from the Pearson Kitchen Manager API.
  `loaddata` extracts data from the named jsons in the foodApp/fixtures directory (which is the default location for the initial datasets).  We may later alter `settings.py` so that we can load from multiple locations, but for now all the starting data remains in the `fixtures/` directory.
 We loaded Ingredients and Cuisines first, since Recipes contains a ManyToManyField for its set of Ingredients, and a ForeignKey reference for the cuisine to which it belongs.

#### Setting up the database on the Rackspace server:


***
