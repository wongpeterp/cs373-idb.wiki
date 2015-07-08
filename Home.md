Welcome to the cs373-idb wiki!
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

   This app should be a useful tool for users wishing to find recipes that fit within a variety of contraints, such as recipes that
   include what a user already has in his or her pantry or refrigerator, low-budget recipes, and recipes that fit a particular 
   type of cuisine.