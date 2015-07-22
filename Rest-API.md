The restful API was implemented using the DJango Restful API framework. Through the restful API framework’s close association with the Django general framework, API implementation was proved to be an easily facilitated task. 

While the API was documented in the apiary API file,  the implementation was performed inside the web application folder of the Django project.  The structure of the API was built through a parent API file, serializers, and a combination of URLs and views.  The main entities the API pulls for are the models of Recipes, Ingredients, and Cuisines.  For each model, a serializer was built to transform the data pulled from the database table that is associated with it.  After serialization the views associated with an API URL would present returning JSON string that was requested by the user of the API.  The UI we present in the documentation allows a way to obtain the raw JSON file through the “GET “ button, however Django’s UI provides an elegant way to display large JSON files. 

The available calls to our Restful API are to obtain lists of recipes, ingredients, and cuisines, yet individual cuisines, recipes, and ingredients can be obtained as noted by the apiary documentation. 

Our design decision for using the Django framework API was chosen because of its simple and clean implementation. 

For the apiary documentation. Please refer to the following page:

[Apiary Link](http://docs.8bytedining.apiary.io/#)


