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

### Use Cases

For use cases that our group designed with and for, please consult the following page:

[Use Cases](https://github.com/wongpeterp/cs373-idb/wiki/Use-Cases)


