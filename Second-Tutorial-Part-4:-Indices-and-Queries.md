|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 3\|Second Tutorial Part 3: Reading And Writing Data]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 5 -->\|Second Tutorial Part 5: QueryHelper, JDBCHelper And Custom Where Clauses]]|

# Richer Where-Clauses
In the previous section, we saw how indices are used to generate lookupBy and lookupWhere methods to access data. In this section, we look at more advanced methods of creating richer where clauses, i.e., ways to define a boolean expression to select one or more records.
- non-db Indices
- simple queries
- custom queries

# Indices
In the [[First Tutorial|First Tutorial Part 1: Benefits Of A Transparent Iterative Model-Driven Approach]] we saw how to define indices on tables, both for integrity purpose (unique indices representing natural identities for the table), and for performance purpose (regular indices for frequent patterns of data access that are being envisioned.

As per [[Tilda JSON Syntax: Object Indices|Tilda JSON Syntax: Object Indices]], there is an extra element in the JSON syntax called "db" which can be set to true or false. This allows to create logical indices for the application that won't be created in the database, but which will generate ```lookupBy``` or ```lookupWhere``` methods. This is useful for example when creating an index over multiple columns but still want to be able to access the data with fewer columns. For example:
```javascript
{ "name": "TestQuestionAnswer"
 ,"description": "Questions and answers for multiple-choice tests"
 ,"columns":[
     { "name":"type"         , "type":"STRING" , "size":  60, "nullable":false        , "description":"Form template type" }
    ,{ "name":"questionSeq"  , "type":"INTEGER"             , "nullable":false        , "description":"Sequence of the question for the test" }
    ,{ "name":"questionId"   , "type":"STRING" , "size":  60, "nullable":false        , "description":"Question id" }
    ,{ "name":"questionLabel", "type":"STRING" , "size": 256, "nullable":false        , "description":"Question label" }
    ,{ "name":"answerSeq"    , "type":"INTEGER"             , "nullable":false        , "description":"Sequence of the answer for the question in the test" }
    ,{ "name":"answerId"     , "type":"STRING" , "size":  60, "nullable":false        , "description":"Answer id" }
    ,{ "name":"answerLabel"  , "type":"STRING" , "size": 256, "nullable":false        , "description":"Answer label" }
    ,{ "name":"correct"      , "type":"BOOLEAN"             , "nullable":false        , "description":"Whether the answer is a correct one or not for that question (technically, there could be more than one)" }
   ]
 ,"primary": { "autogen": true, "keyBatch": 500 }
 ,"indices": [ 
     { "name":"FormAnswer", "columns":["type", "questionId", "answerSeq"] }
    ,{ "name":"Form"      , "columns":["type"]                          , "orderBy":["questionId", "answerSeq"], "db":false }
   ]
}
```

The object ```TestQuestionAnswer``` defines a unique index over ```type```, ```questionId``` and ```answerSeq```, but it's totally expected to allow the application to get a list of all question/answers for a single Test type, and so the second non-unique index is declared with ```"db":"false"```. This methods generated will be:
```java
TestQuestionAnswer_Data lookupByFormAnswer(String type, String questionId, int answerSeq)
throws Exception;

List<TestQuestionAnswer_Data> lookupWhereForm(Connection C, String type, int Start, int Size)
throws Exception;
```

# Queries
The next level of richness comes with defining queries with more flexible where-clauses. Indices with ```"db":"false"``` can easily be expressed as queries as well.
```javascript
,"queries": [
    { "name"  :"Form",
      "description": "blah blah",
      "from"  : [], 
      "wheres": [
          { "db": "*", "clause": "((type=?() AND deleted is null AND lastUpdated >= ?(Start) AND lastUpdated < ?(End)" }
       ],
      "orderBy": ["questionId asc", "answerSeq asc" ]
    }
  ]
```

Here, we created a query that pretty much functions like the ```Form``` index, but with some extra logic:
- excluding deleted records
- returning records within a range for ```lastUpdated```.

The syntax for [[queries|Tilda JSON Syntax: Object And View Queries]] describe the main elements. You can:
- Specify additional tables that would be joined as per the from-clause of an SQL statement, i.e., you have to specify all the join constraints in your where-clause.
- In the future, one will be able to specify where-clauses that would apply to specific database targets. a ```"db":"*"``` simply states the query would work across all databases targeted by the application.
- If you specify an ```orderBy```, you'll bet a ```lookupWhere``` vs a ```lookupBy```.
- The syntax for where-clauses is simple but has a few rules:
  - the ```?``` character is used for parameter placing with a syntax (similar to regular SQL) followed by parentheses. These can be empty, as in ```?()```, or specify an additional name, as in ```?(Start)``` which allows you to not only define multiple values for the same column, but also add extra semantics in the parameter defined for the generated method.
  - The ```?()``` construct must be lexically close to the column it would bind to, i.e., separated by an operator. This limit for example the ability to create much more complex queries with ```in``` clauses, or calling more complex functions etc...
```
List<TestQuestionAnswer_Data> lookupWhereForm
    (Connection C, String type
                 , ZonedDateTime lastUpdatedStart
                 , ZonedDateTime lastUpdatedEnd
                 , int Start, int Size)
throws Exception;
```

:balloon: **NOTE**: Always think hard about your names. Both indices and queries result in ```lookupBy``` and ```lookupWhere``` methods being generated. Tilda will check that the names are unique across the two sets of definitions, but your name should convey what each is doing clearly.

:balloon: **NOTE**: Although Tilda uses a compiler to make sense of the where-clause and detect the bindings, it still cannot guarantee that the generated query will work as expected at runtime. Make sure you test your code.

# Query Helper
The next level or richness for defining where-clauses involves essentially custom queries written in Java using the QueryHelper class.


# Record Processors
