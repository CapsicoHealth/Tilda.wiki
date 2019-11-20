|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 6\|Second Tutorial Part 6: Object Processors]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 8 -->\|Second Tutorial Part 8: JSON and CSV Export]]|

# Output Maps
An important feature of Tilda is its built-in support for various output formats. [[Output maps|Tilda JSON Syntax: Object And View Output Maps]] are the way to automate that process and currently supports 3 forms (CSV, JSON and NVP) and even includes a sync protocol implementation.

As defined in [[Output maps|Tilda JSON Syntax: Object And View Output Maps]], the Tilda JSON definition is straightforward: you give a name to your mapping (which could be ""), you specify the columns you want included, and then the types of mappings you want. All of this results in additional APIs and capabilities both in the DATA and FACTORY classes. Let's go through an example:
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
      { "name"  :"Form",
        "description": "blah blah",
        "from"  : [], 
        "wheres": [
            { "db": "*", "clause": "formRefnum=?()" }
         ],
        "orderBy": ["questionSeq asc" ]
      }
    ]
  ,"outputMaps":[
      { "name": "", "columns": ["*"], "outTypes":["CSV","JSON"] }
    ]
 }
```

