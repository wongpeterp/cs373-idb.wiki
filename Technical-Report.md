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

   The site makes use of the API from [Pearson Kitchen Manager](http://developer.pearson.com/apis/pearson-kitchen-manager) in order to acquire information about the attributes of various foods, and then constructs relationships among the three models (recipes, ingredients, and cuisines) based on those attributes.  Expanding the functionality of this site will involve creating a database for this information and implementing searching and sorting of important attributes.

### The Problem

### Use Cases


##Design

### RESTful API

### DB models
  Within the database, we will have three models:
* Recipes
   * Attributes
 >A **recipe** will be identified by its recipe_id, which serves as the primary key.
 Other attributes of the recipe include its name, url, cooking method, image, and a thumbnail of that image.  These    attributes are not directly related to the other models, and will be extended to include fields such as
 nutrition information and price.
   * DB relations:
 >Each recipe belongs to a particular cuisine, identified by the ForeignKey(Cuisine), and while there exist multiple        recipes for any given cuisine, no two cuisines apply to the same recipe.
  
* Ingredients
 >An **ingredient** will be identified by its ingredient_id, and will have attributes such as nutritional  information, name, 
   *DB relations:


* Cuisines
>



##Tests

unit tests of the models

##Other

Proof-read your report. Get another group to read it. Read it aloud.
Create diagrams with captions.
Create sections and subsections effectively.