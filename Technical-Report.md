# Name: Mary Had A Little Lambda

***

# Members:
* Peter Wong
* Marguerite West-Driga
* Mario Solis
* Jesus De La O
* Derek Cornelius

***

##Introduction

### The Problem

### Use Cases


##Design

### RESTful API

### DB models
  Within the database, we will have three models:
* Recipes
>A recipe will be identified by its recipe_id, which serves as the primary key.
 Other attributes of the recipe include its name, url, cooking method, image, and a thumbnail of that image.  These    attributes are not directly related to the other models, and will be extended to include fields such as
 nutrition information and price.
 Each recipe belongs to a particular cuisine, identified by the ForeignKey(Cuisine), and while there exist multiple       recipes for any given cuisine, no two cuisines apply to the same recipe.

* Ingredients
* Cuisines



##Tests

unit tests of the models

##Other

Proof-read your report. Get another group to read it. Read it aloud.
Create diagrams with captions.
Create sections and subsections effectively.