|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 6\|Second Tutorial Part 6: Object Processors]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 8 -->\|Second Tutorial Part 8: JSON and CSV Export]]|

# Output Maps
An important feature of Tilda is its built-in support for various output formats. [[Output maps|Tilda JSON Syntax: Object And View Output Maps]] are the way to automate that process and currently supports 3 forms (CSV, JSON and NVP) and even includes a sync protocol implementation.

As defined in [[Output maps|Tilda JSON Syntax: Object And View Output Maps]], the Tilda JSON definition is straightforward: you give a name to your mapping (which could be ""), you specify the columns you want included, and then the types of mappings you want. All of this results in additional APIs and capabilities both in the DATA and FACTORY classes. Let's go through an example and create a new view to capture all the tests taken, with their questions and answers:
- The view joins ```Form```, ```User```, ```TestAnswer``` and ```TestQuestionAnswer```.
- The table ```TestQuestionAnswer``` really provides meta-data for questions and answers and doesn't have a direct foreign key to, so we have to explicitly declare the join.
- The where-clause excludes forms or answers that have been deleted.
- We create two queries to lookup forms by their primary key or look up everything

```javascript
 { "name": "TestAnswer_View"
  ,"description": "A pivoted view of SAT_01 forms"
  ,"columns":[
      { "sameAs": "Form.refnum"  , "name":"formRefnum"   }
     ,{ "sameAs": "Form.type"    , "name":"formType"     }
     ,{ "sameAs": "Form.fillDate", "name":"formFillDate" }
     ,{ "sameAs": "User.refnum"  , "name":"userRefnum"   }
     ,{ "sameAs": "User.id"      , "name":"userId"       }
     ,{ "sameAs": "TestAnswer.timeMillis"   }
     ,{ "sameAs": "TestAnswer.correct"      }
     ,{ "sameAs": "TestQuestionAnswer.questionLabel"}
     ,{ "sameAs": "TestQuestionAnswer.questionSeq"}
     ,{ "sameAs": "TestQuestionAnswer.answerLabel"}
    ]
  ,"joins": [
      { "object": "TestQuestionAnswer"
      , "joinType": "LEFT"
      , "on": [ { "db":"*", "clause":"TestQuestionAnswer.\"questionId\" = TestAnswer.\"questionId\" and TestQuestionAnswer.\"answerId\" = TestAnswer.\"answerId\"" }
              ]
      }
    ]
  ,"subWhereX":{
      "clause":["    Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Look at all forms and answers that have not been deleted."
                    ]
    }
  ,"queries": [
      { "name"  :"FormByQuestionSeq"
       ,"description": "blah blah"
       ,"from"  : []
       ,"wheres": [
            { "db": "*", "clause": "formRefnum=?()" }
         ]
       ,"orderBy": ["questionSeq asc" ]
      }
     ,{ "name"  :"AllByFilldateDesc"
       ,"description": "blah blah"
       ,"from"  : []
       ,"wheres": [
            { "db": "*", "clause": "1=1" }
         ]
       ,"orderBy": ["formFillDate desc", "formRefnum" ]
      }
    ]
 }
```

This will generate the Java objects to support that view, including the Data and Factory classes. That view will have a ```lookupFormByQuestionSeq``` method that will take a ```formRefnum``` as its parameter and a ```lookupAllByFilldateDesc``` method with no specific parameter. Such a view would be useful for example for a service allowing a UI to display the details about a test. You can imagine how this view returns one row per question in the test and its associated answer, along with some meta-data about the test itself (the "Form"), and the user.

# APIs
Now, how would you communicate that data back to a browser for example? You'd need to output the results from that view to JSON. How would you create a dump of that view to be viewed in Excel for example? You'd need to output the results to a CSV file. Let's declare the output maps:
```javascript
  ,"outputMaps":[
      { "name": "", "columns": ["*"], "outTypes":["CSV","JSON"] }
    ]
```

What are the APIs generated as a result of this definition for the Factory class?
```java
public static String getCSVHeader();

public static void toCSV(Writer out
                        ,TestAnswer_View_Data obj
                        )
                   throws java.io.IOException;

public static void toCSV(Writer Out
                        ,List<TestAnswer_View_Data> L
                        ,boolean includeHeader
                        )
                   throws java.io.IOException;

public static void toJSON(Writer Out
                         ,List<TestAnswer_View_Data> L
                         ,String lead
                         ,boolean fullList
                         )
                   throws java.io.IOException;

public static void toJSON(Writer Out
                         ,TestAnswer_View_Data obj
                         ,boolean fullObject
                         )
                   throws java.io.IOException;
```

In addition, the Data class now implements ```tilda.interfaces.JSONable``` to allow for dynamic behaviors will cover below.

# Usage in Java code
We are not going to go into servlet territory for this example and will simply extend our command line test program with a way to export the data as CSV or JSON. We'll also provide a simple piece of code to generate sample dummy data for this to work.

``java

``





