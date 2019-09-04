<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Pivots
Pivoting data is one of the most powerful data preparation processes. A lot of data is presented in row-based format which becomes a lot easier to use when transformed into column-based data. Much survey of form-based data is available in row-based formats. In healthcare for example, assessment forms such as [[OASIS-D|]], [[CAHPS|]] or [[HIS|]] form the basis for many measures and having data presented as columns is critical. Many other situations, like rolling up various counts of things, are easier to digest in an easy-to-use column format.

Conceptually, the simplest way to think about Pivoting is as rotating your data 90 degrees so that rows become columns. In the following example, we look at a fictitious satisfaction survey SAT_01 consisting of 4 questions (Q1 through Q4) with values from 1 to 10 (from least to most satisfied). The following table is a very common representation of that data, where formId is a foreign key to another table containing form-level details such as for example, the data the form was entered, the user who entered the form etc...


|formId|field|value|
|------|-----|-----|
|111   |Q1   |10   |
|111   |Q2   |8    |
|111   |Q3   |8    |
|111   |Q4   |6    |
|222   |Q1   |9    |
|222   |Q2   |7    |
|222   |Q3   |7    |
|222   |Q4   |5    |


|formId|templateId|fillDate   |userId|
|------|----------|-----------|------|
|111   |SAT_01    |2019-09-03 |543567|
|222   |SAT_01    |2019-09-03 |634568|

A very common task, for online applications as well as analytics one is to transform that data by pivoting it in the following way:

|formId|templateId|fillDate   |userId|Q1 |Q2 |Q3 |Q4 |
|------|----------|-----------|------|---|---|---|---|
|111   |SAT_01    |2019-09-03 |543567|10 |8  |8  |6  |
|222   |SAT_01    |2019-09-03 |634568|9  |7  |7  |5  |

This works obviously when you know in advance the columns you want to create. In real life, hopefully, such data is often supported by some meta-data where you know explicitly the questions, types of values and so on. We have worked with some customers where some forms were frequently changed without any thought about versioning, making any type of pivoting, and standardized analytics , hard to achieve.


```javascript
// A regular view column
{ "sameAs":"someSchema.SomeTable.someColumn" // let's assume it's a date time column
 ,"name": "someColumnX"
 ,"coalesce":'1111-11-11'
 ,"as":"_2"
 ,"description":"Type"
 ,"formulaOnly": true|false
 ,"joinOnly": true|false
}

// An aggregate view column
{ "sameAs":"someSchema.SomeTable.someColumnInt" 
 ,"name": "someColumnIntX"
 ,"description":"ColumnInt X blah blah blah"
 ,"aggregate": "SUM"|"AVG"|"MIN"|"FIRST"|"MAX"|"LAST"|"DEV"|"VAR"|"COUNT"|"ARRAY"
 ,"orderBy":["col1","col2"]
 ,"distinct": true|false
 ,"filter": "\"colA\" > 10"
}

// An expression view column
{ "sameAs":"someSchema.SomeTable.someColumnDateTime" // let's assume it's a date time column
 ,"name": "someColumnDateTimeX"
 ,"description":"ColumnDate X blah blah blah"
 ,"expression":"?::DATE" // convert to a DATE
 ,"type": "DATE" // new type
 ,"size": 2 // only for STRING type expressions
}

// A .* view column
{ "sameAs":"someSchema.SomeTable2.*"
 ,"prefix":"abc_"
 ,"exclude":["col1","col2"]
 ,"block":["colA","colB"]
}
```

The main fields are:
* **sameAs**: the mandatory source of the column, which could come from a Table or another View. the format is <package_name>.<schema_name>.<table_name|view_name>.<column_name>. If referencing a column in the same schema as the defined view, <package_name>.<schema_name> doesn't need to be specified.
* **name**: an optional renaming of the column. This is useful if creating a view over multiple tables where there are duplicate column names. See the [[Tilda Naming Convention|Tilda Naming Convention]].
* **coalesce**: a value to coalesce to in case the original column has a null value. Tilda will check that the value is compatible to the type of the underlying column.
* **as**: A string, typically of the form "_2" or "_3" that is used to identify which joined table/view to use in case of a naming conflict.