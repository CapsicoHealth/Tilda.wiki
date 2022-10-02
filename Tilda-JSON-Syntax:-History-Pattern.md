<-- [[Object Syntax|Tilda JSON Syntax: Objects]]


# History Pattern
Most enterprise application require changes to data to be audited, to maintain a history of the values in a record. With Tilda, it's very trivial to define a "sister" table that stays in sync with the master table and where copies of record changes can be kept.


```js
     ,"history":[
         { "columns":["colA", "colB", "col123*"], "mask":"******" }
        ,{ "columns":["txt"]                    , "mask":"CONTENT BLOCKED" }
        ,{ "columns":["id1", "id2"]             , "mask":"-1" }
       ]
```

Rules:
- The value of the mask is checked against the type of the column, so providing a mask value of "abc" to an integer field will cause validation to fail.
- An empty value is accepted for STRING columns, though discouraged in practice.
- Specifying the same column more than once will fail.
- The list of columns allow for wildcards as per the standard Tilda rules ('*' alone, at the front or back of a value, never in the middle). Note that the previous rules about duplicates remains enforced if wildcards are employed.
- Once a column is marked as masked, the property is propagated to sameAs and view columns automatically.
- The internal state of the object (its data elements) will not change. "Activating" masking will only affect methods that output data from the object, for example, toString, toCSV and toJSON.

The fields are:
* **columns**: An array containing one or more column names, including wildcards.
* **mask**: a value that is compatible with the type of the column(s) specified.

This feature doesn't affect the schema definition or any SQL-level outputs of the framework and is only used in an application context in Java.

