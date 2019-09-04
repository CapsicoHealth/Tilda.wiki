<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Pivots
Pivoting data is one of the most powerful data preparation processes. A lot of data is presented in row-based format which becomes a lot easier to use when transformed into column-based data. Much survey of form-based data is available in row-based formats. In healthcare for example, assessment forms such as [[OASIS-D|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/HomeHealthQualityInits/Downloads/draft-OASIS-D-Guidance-Manual-7-2-2018.pdf]], [[CAHPS|https://www.hcahpsonline.org/globalassets/hcahps/quality-assurance/2019_qag_v14.0.pdf]] or [[HIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/Hospice-Quality-Reporting/Downloads/HIS_Manual_V201.pdf]] form the basis for many measures and having data presented as columns is critical. Many other situations, like rolling up various counts of things, are easier to digest in an easy-to-use column format.

Conceptually, the simplest way to think about Pivoting is as rotating your data 90 degrees so that rows become columns. In the following example, we look at a fictitious satisfaction survey SAT_01 consisting of 4 questions (Q1 through Q4) with values from 1 to 10 (from least to most satisfied). The following table is a very common representation of that data, where formId is a foreign key to another table containing form-level details such as for example, the data the form was entered, the user who entered the form etc...


|formRefnum|field|value|
|----------|-----|-----|
|111       |Q1   |10   |
|111       |Q2   |8    |
|111       |Q3   |8    |
|111       |Q4   |6    |
|222       |Q1   |9    |
|222       |Q2   |7    |
|222       |Q3   |7    |
|222       |Q4   |5    |


|refnum|type      |fillDate   |userRefnum|
|------|----------|-----------|----------|
|111   |SAT_01    |2019-09-03 |543567    |
|222   |SAT_01    |2019-09-03 |634568    |


A very common task, for online applications as well as analytics one is to transform that data by pivoting it in the following way, where the type of the form is known (i.e., SAT_01):


|refnum|fillDate   |userId|Q1 |Q2 |Q3 |Q4 |
|------|-----------|------|---|---|---|---|
|111   |2019-09-03 |543567|10 |8  |8  |6  |
|222   |2019-09-03 |634568|9  |7  |7  |5  |


This works obviously when you know in advance the columns you want to create. In real life, hopefully, such data is often supported by some meta-data where you know explicitly the questions, types of values and so on. We have worked with some customers where some forms were frequently changed without any thought about versioning, making any type of pivoting, and standardized analytics, hard to achieve. This generally needs to be remediated organizationally.

Let's look at how you'd specify such a setup in Tilda. Let's start with the baseline tables:

```javascript
 { "name": "Form"
  ,"description": "User-entered forms"
  ,"columns":[
      { "name":"userRefnum", "sameas":"User.refnum"    , "nullable":false, "description":"The user who created the form" }
     ,{ "name":"type"      , "type":"STRING", "size":40, "nullable":false, "description":"Form template type" }
     ,{ "name":"fillDate"  , "type":"DATETIME",             "nullable": true ,  "description":"The date for the captured last process state update" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"foreign": [
      { "name":"Patient"     , "srcColumns":["patientRefnum"   ], "destObject": "Patient"    }
    ]
  ,"indices": [ 
      { "name": "Type"       , "columns": ["type"], "orderBy": ["fillDate"]}
     ,{ "name": "All"                             , "orderBy": ["lastUpdated"]}
    ]
 }
,{ "name": "FormAnswer"
  ,"description": "Form answers"
  ,"columns":[
      { "name":"formRefnum" , "sameas": "Form.refnum", "nullable": false, "invariant": true, "description":"The form's refnum"  },
     ,{ "name":"field"     , "type":"STRING"              , "nullable": false, "size": 60       , "description":"question code" },
     ,{ "name":"value"     , "type":"STRING"              , "nullable": true , "size": 4000     , "description":"answer code" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"foreign": [
         { "name":"Form" ,  "srcColumns":["formRefnum"], "destObject": "Form" }
       ]
  ,"indices": [ 
         { "name":"FormAnswer"  , "columns":["formRefnum", "field"         ]}
        ,{ "name":"All"         , "columns":[]                                 , "orderBy":["lastUpdated"]}
    ]
 }
```

The main fields are:
* **sameAs**: the mandatory source of the column, which could come from a Table or another View. the format is <package_name>.<schema_name>.<table_name|view_name>.<column_name>. If referencing a column in the same schema as the defined view, <package_name>.<schema_name> doesn't need to be specified.
* **name**: an optional renaming of the column. This is useful if creating a view over multiple tables where there are duplicate column names. See the [[Tilda Naming Convention|Tilda Naming Convention]].
* **coalesce**: a value to coalesce to in case the original column has a null value. Tilda will check that the value is compatible to the type of the underlying column.
* **as**: A string, typically of the form "_2" or "_3" that is used to identify which joined table/view to use in case of a naming conflict.