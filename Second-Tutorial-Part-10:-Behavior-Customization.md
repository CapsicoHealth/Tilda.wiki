|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 9\|Second Tutorial Part 9: JSON and CSV Export]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 11 -->\|Second Tutorial Part 11: One More Thing...]]|

An important part of the Tilda architecture is that it separates the generated classes from the application-level classes that you can customize. Not only can you add new methods in either the Factory or Data classes as we have highlighted in this tutorial, but there are also methods you can override. Based on the object's definition, a variety of methods with empty bodies will be defined in the generated application classes.

:balloon: **NOTE**: Default implementations of required overridable methods will be generated the first time a class is introduced in the system. If an object's definition is changed during the course of development, then the application-class won't be re-generated and a compiler error might occur as a result. For example, you might change the ```OCC``` status of a class and suddenly your App class should define its own ```touch``` method. Most modern IDEs will flag this and even offer a quick way to add the method to our class which you can then complete with an implementation.

For the purpose of this tutorial, we'll look at a ```Dummy``` table in our tutorial defined as such:
```javascript
    ,{ "name":"Dummy"
      ,"description":"Dummy class for testing purpose"
      ,"occ":false
      ,"columns":[
          { "name":"nameFirst", "type":"STRING" , "size":255, "nullable":false
           ,"description":"A first name"
          }
         ,{ "name":"nameLast" , "type":"STRING" , "size":255, "nullable":false
           ,"description":"A last name"
          }
         ,{ "name":"nameNorm" , "type":"STRING" , "size":255, "nullable":false, "mode":"AUTO"
           ,"description":"A normalized name as upper(nameLast+','+nameFirst)."
          }
         ,{ "name":"charCount", "type":"INTEGER"            , "nullable":true , "mode":"CALCULATED"
           ,"description":"An application-side only count of the character length of nameNorm."
          }
        ]
      ,"primary": { "autogen": true, "keyBatch": 500 }
      ,"indices": [ 
          { "name":"nameNorm", "columns": ["nameNorm"] }
        ]
     }
```

# Getters And Setters
Getters and setters are declared as final in the generated Data base class. They are not overridable: this decision was taken lightly: because the behavior of a setter or getter is complex, they shouldn't be overridden in general and introduced too many issues in earlier versions of the framework.

However, if a column is defined as ```"mode":"CALCULATED"```, the getter will be declared as abstract in the base class and therefore will need to be concretized in the application-level Data class.

# OCC (Optimistic Concurrency control)
By default, all objects are OCC-enabled and key life-cycle management columns such as ```created```, ```lastpdated``` and ```deleted``` are automatically generated. However, if the object is declared with ```"occ":false```, those fields won't be defined and an abstract ```touch()``` method will defined.

# Object Life-Cycle Events
Before an object is written to the database, 

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 9\|Second Tutorial Part 9: JSON and CSV Export]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 11 -->\|Second Tutorial Part 11: One More Thing...]]|