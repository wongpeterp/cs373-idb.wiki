##Design

### RESTful API

For API details, please refer to the page documenting the restful API.

[Rest_API](https://github.com/wongpeterp/cs373-idb/wiki/Rest-API)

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

### Search functionality
Our initial plan had been to implement search using django-watson, but that
eventually seemed to be too powerful and extensive an application for our purposes.  As a result, we ended up using the advice and source code from Django core developer Julien Phalip, whose blog post ["Adding search to a Django Site in a Snap"](http://julienphalip.com/post/2825034077/adding-search-to-a-django-site-in-a-snap) provided an ostensibly small and simple set of modifications to our Django setup (mostly to views.py, with an additional file search.py).  If this were a long-term project, it would make more sense to utilize some tool like Haystack or django-watson, especially since those tools would more likely be part of the canonical django process.
 One challenging portion of this implementation was the use of Query set objects, located in the Q module from django.db.models.  This was largely challenging (given the time constraints, not for lack of [documentation](https://docs.djangoproject.com/en/1.8/topics/db/queries/). Since we were accustomed to working almost entirely with json objects and python iterables, working with non-iterable objects was somewhat difficult to handle, and involved a considerable number of casts and conversions of the correct query set objects. 


### Use Cases

For use cases that our group designed with and for, please consult the following page:

[Use Cases](https://github.com/wongpeterp/cs373-idb/wiki/Use-Cases)


