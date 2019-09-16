<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Pivots
Pivoting data is one of the most powerful data preparation processes. A lot of data is presented in row-based format which becomes a lot easier to use when transformed into column-based data. Much survey of form-based data is available in row-based formats. In healthcare for example, assessment forms such as [[OASIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/HomeHealthQualityInits/Downloads/draft-OASIS-D-Guidance-Manual-7-2-2018.pdf]], [[CAHPS|https://www.hcahpsonline.org/globalassets/hcahps/quality-assurance/2019_qag_v14.0.pdf]] or [[HIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/Hospice-Quality-Reporting/Downloads/HIS_Manual_V201.pdf]] form the basis for many measures and having data presented as columns is critical. Many other situations, like rolling up various counts of things, are easier to digest in an easy-to-use column format.

Conceptually, the simplest way to think about Pivoting is as rotating your data 90 degrees so that rows become columns. In the following example, we look at a fictitious satisfaction survey SAT_01 consisting of 4 questions (Q1 through Q3) with values from 1 to 10 (from least to most satisfied) and one question, Q4, with free form text for comments. The following table is a very common representation of that data, where formId is a foreign key to another table containing form-level details such as for example, the data the form was entered, the user who entered the form etc...


|refnum|type      |fillDate   |userRefnum|
|------|----------|-----------|----------|
|111   |SAT_01    |2019-09-03 |543567    |
|222   |SAT_01    |2019-09-03 |634568    |


|formRefnum|field|value|
|----------|-----|-----|
|111       |Q1   |10   |
|111       |Q2   |8    |
|111       |Q3   |8    |
|111       |Q4   |Blah...|
|222       |Q1   |9    |
|222       |Q2   |7    |
|222       |Q3   |7    |
|222       |Q4   |Bleh...|


A very common task, for online applications as well as analytics one is to transform that data by pivoting it in the following way, where the type of the form is known (i.e., SAT_01):


|formRefnum|formFillDate|formUserRefnum|Q1 |Q2 |Q3 |Q4     |
|----------|------------|--------------|---|---|---|-------|
|111       |2019-09-03  |543567        |10 |8  |8  |Blah...|
|222       |2019-09-03  |634568        |9  |7  |7  |Bleh...|


This works obviously when you know in advance the columns you want to create. In real life, hopefully, such data is often supported by some meta-data where you know explicitly the questions, types of values and so on. We have worked with some customers where some forms were frequently changed without any thought about versioning, making any type of pivoting, and standardized analytics, hard to achieve. This generally needs to be remediated organizationally.


## Base-line tables
Let's look at how you'd specify such a setup in Tilda. Let's start with the baseline tables/objects User, Form and FormAnswer:

```javascript
 { "name":"User"
  ,"description":"Users"
  ,"columns":[
      { "name":"id"   , "type":"STRING", "size": 40, "nullable":false, "description":"The user's id"    }
     ,{ "name":"email", "type":"STRING", "size":255, "nullable":false, "description":"The user's email" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"indices": [ 
      { "name":"Id"   , "columns": ["id"   ] }
     ,{ "name":"Email", "columns": ["email"] }
     ,{ "name":"All"                        , "orderBy": ["lastUpdated"]}
    ]
 }

,{ "name": "Form"
  ,"description": "User-entered forms"
  ,"columns":[
      { "name":"userRefnum", "sameas":"User.refnum"    , "nullable":false, "description":"The user who created the form" }
     ,{ "name":"type"      , "type":"STRING", "size":40, "nullable":false, "description":"Form template type" }
     ,{ "name":"fillDate"  , "type":"DATETIME"         , "nullable":true , "description":"The date the form was filled" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"foreign": [
      { "name":"User"  , "srcColumns":["userRefnum"   ], "destObject": "User"    }
    ]
  ,"indices": [ 
      { "name": "Type" , "columns": ["type"], "orderBy": ["fillDate"]}
     ,{ "name": "All"                       , "orderBy": ["lastUpdated"]}
    ]
 }

,{ "name": "FormAnswer"
  ,"description": "Form answers"
  ,"columns":[
      { "name":"formRefnum", "sameas":"Form.refnum"       , "nullable": false, "invariant": true, "description":"The form's refnum" },
     ,{ "name":"field"     , "type":"STRING", "size": 60  , "nullable": false                   , "description":"question/field id" },
     ,{ "name":"value"     , "type":"STRING", "size": 4000, "nullable": true                    , "description":"answer value" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"foreign": [
      { "name":"Form" ,  "srcColumns":["formRefnum"], "destObject": "Form" }
    ]
  ,"indices": [ 
      { "name":"FormAnswer", "columns":["formRefnum", "field"]}
     ,{ "name":"All"       , "columns":[]                     , "orderBy":["lastUpdated"]}
    ]
 }
```

These are pretty vanilla definitions as per the [[Object Syntax|Tilda JSON Syntax: Objects]]:
* Tilda will automatically add a primary key "refnum" that is auto-generated.
* Tilda will add life-cycle tracking timestamp columns "created", "lastUpdated" and "deleted".
* Tilda will add a timezone tracking field fillDateTZ automatically to support the date-time column fillDate.

The SQL generated under the covers should be self-evident (T in Tilda stands for Transparent) and look like:
```sql
create table if not exists TILDATEST.User -- Users
 (  "refnum"       bigint        not null   -- The primary key for this record
  , "id"           varchar(40)   not null   -- The user's id
  , "email"        varchar(255)  not null   -- The user's email
  , "created"      timestamptz   not null DEFAULT now()   -- The timestamp for when the record was created. (TILDATEST.User)
  , "lastUpdated"  timestamptz   not null DEFAULT now()   -- The timestamp for when the record was last updated. (TILDATEST.User)
  , "deleted"      timestamptz              -- The timestamp for when the record was deleted. (TILDATEST.User)
  , PRIMARY KEY("refnum")
 );
COMMENT ON TABLE TILDATEST.User IS E'Users';
COMMENT ON COLUMN TILDATEST.User."refnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.User."id" IS E'The user''s id';
COMMENT ON COLUMN TILDATEST.User."email" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.User."created" IS E'The timestamp for when the record was created. (TILDATEST.User)';
COMMENT ON COLUMN TILDATEST.User."lastUpdated" IS E'The timestamp for when the record was last updated. (TILDATEST.User)';
COMMENT ON COLUMN TILDATEST.User."deleted" IS E'The timestamp for when the record was deleted. (TILDATEST.User)';
CREATE UNIQUE INDEX IF NOT EXISTS User_Id ON TILDATEST.User ("id");
CREATE UNIQUE INDEX IF NOT EXISTS User_Email ON TILDATEST.User ("email");
CREATE INDEX IF NOT EXISTS User_All ON TILDATEST.User ("lastUpdated" ASC);
delete from TILDA.Key where "name" = 'TILDATEST.USER';
insert into TILDA.Key ("refnum", "name", "max", "count", "created", "lastUpdated") values ((select COALESCE(max("refnum"),0)+1 from TILDA.Key), 'TILDATEST.USER',(select COALESCE(max("refnum"),0)+1 from TILDATEST.User), 500, current_timestamp, current_timestamp);


create table if not exists TILDATEST.Form -- User-entered forms
 (  "refnum"       bigint        not null   -- The primary key for this record
  , "userRefnum"   bigint        not null   -- The user who created the form
  , "type"         varchar(40)   not null   -- Form template type
  , "fillDateTZ"   character(5)             -- Generated helper column to hold the time zone ID for 'fillDate'.
  , "fillDate"     timestamptz              -- The date the form was filled
  , "created"      timestamptz   not null DEFAULT now()   -- The timestamp for when the record was created. (TILDATEST.Form)
  , "lastUpdated"  timestamptz   not null DEFAULT now()   -- The timestamp for when the record was last updated. (TILDATEST.Form)
  , "deleted"      timestamptz              -- The timestamp for when the record was deleted. (TILDATEST.Form)
  , PRIMARY KEY("refnum")
  , CONSTRAINT fk_Form_User FOREIGN KEY ("userRefnum") REFERENCES TILDATEST.User ON DELETE restrict ON UPDATE cascade
  , CONSTRAINT fk_Form_fillDate FOREIGN KEY ("fillDateTZ") REFERENCES TILDA.ZoneInfo ON DELETE restrict ON UPDATE cascade
 );
COMMENT ON TABLE TILDATEST.Form IS E'User-entered forms';
COMMENT ON COLUMN TILDATEST.Form."refnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Form."userRefnum" IS E'The user who created the form';
COMMENT ON COLUMN TILDATEST.Form."type" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Form."fillDateTZ" IS E'Generated helper column to hold the time zone ID for ''fillDate''.';
COMMENT ON COLUMN TILDATEST.Form."fillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Form."created" IS E'The timestamp for when the record was created. (TILDATEST.Form)';
COMMENT ON COLUMN TILDATEST.Form."lastUpdated" IS E'The timestamp for when the record was last updated. (TILDATEST.Form)';
COMMENT ON COLUMN TILDATEST.Form."deleted" IS E'The timestamp for when the record was deleted. (TILDATEST.Form)';
CREATE INDEX IF NOT EXISTS Form_Type ON TILDATEST.Form ("type", "fillDate" ASC);
CREATE INDEX IF NOT EXISTS Form_All ON TILDATEST.Form ("lastUpdated" ASC);
delete from TILDA.Key where "name" = 'TILDATEST.FORM';
insert into TILDA.Key ("refnum", "name", "max", "count", "created", "lastUpdated") values ((select COALESCE(max("refnum"),0)+1 from TILDA.Key), 'TILDATEST.FORM',(select COALESCE(max("refnum"),0)+1 from TILDATEST.Form), 500, current_timestamp, current_timestamp);


create table if not exists TILDATEST.FormAnswer -- Form answers
 (  "refnum"       bigint         not null   -- The primary key for this record
  , "formRefnum"   bigint         not null   -- The form's refnum
  , "field"        varchar(60)    not null   -- question/field id
  , "value"        varchar(4000)             -- answer value
  , "created"      timestamptz    not null DEFAULT now()   -- The timestamp for when the record was created. (TILDATEST.FormAnswer)
  , "lastUpdated"  timestamptz    not null DEFAULT now()   -- The timestamp for when the record was last updated. (TILDATEST.FormAnswer)
  , "deleted"      timestamptz               -- The timestamp for when the record was deleted. (TILDATEST.FormAnswer)
  , PRIMARY KEY("refnum")
  , CONSTRAINT fk_FormAnswer_Form FOREIGN KEY ("formRefnum") REFERENCES TILDATEST.Form ON DELETE restrict ON UPDATE cascade
 );
COMMENT ON TABLE TILDATEST.FormAnswer IS E'Form answers';
COMMENT ON COLUMN TILDATEST.FormAnswer."refnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.FormAnswer."formRefnum" IS E'The form''s refnum';
COMMENT ON COLUMN TILDATEST.FormAnswer."field" IS E'question/field id';
COMMENT ON COLUMN TILDATEST.FormAnswer."value" IS E'answer value';
COMMENT ON COLUMN TILDATEST.FormAnswer."created" IS E'The timestamp for when the record was created. (TILDATEST.FormAnswer)';
COMMENT ON COLUMN TILDATEST.FormAnswer."lastUpdated" IS E'The timestamp for when the record was last updated. (TILDATEST.FormAnswer)';
COMMENT ON COLUMN TILDATEST.FormAnswer."deleted" IS E'The timestamp for when the record was deleted. (TILDATEST.FormAnswer)';
CREATE UNIQUE INDEX IF NOT EXISTS FormAnswer_FormAnswer ON TILDATEST.FormAnswer ("formRefnum", "field");
CREATE INDEX IF NOT EXISTS FormAnswer_All ON TILDATEST.FormAnswer ("lastUpdated" ASC);
delete from TILDA.Key where "name" = 'TILDATEST.FORMANSWER';
insert into TILDA.Key ("refnum", "name", "max", "count", "created", "lastUpdated") values ((select COALESCE(max("refnum"),0)+1 from TILDA.Key), 'TILDATEST.FORMANSWER',(select COALESCE(max("refnum"),0)+1 from TILDATEST.FormAnswer), 500, current_timestamp, current_timestamp);
```

## The pivot view definition
The next step is of course to define the view that will do the pivoting. For our needs, it would look like this:

```javascript
 { "name": "Form_SAT01_PivotView"
  ,"description": "A pivoted view of SAT_01 forms"
  ,"columns":[
      { "sameas": "Form.refnum"     , "name":"formRefnum"     }
     ,{ "sameas": "Form.fillDate"   , "name":"formFillDate"   }
     ,{ "sameas": "User.refnum"     , "name":"formUserRefnum" }
     ,{ "sameas": "User.email"      , "name":"formUserEmail"  }
     ,{ "sameas": "FormAnswer.value", "aggregate":"MAX"       }
    ]
  ,"subWhereX":{
      "clause":["    Form.type = 'SAT_01'" 
               ,"and Form.deleted is null"
               ,"and FormAnswer.deleted is null"
               ]
     ,"description":["Only look at SAT_01 forms and answers that have not been deleted."
                    ]
    }
  ,"pivots":[
      { "on": "FormAnswer.field" 
       ,"aggregates":[
           { "name":"value", "prefix":"" }
         ]
       ,"values":[ { "value":"Q1", "expression":"Tilda.toInt(?,null)", "type":"INTEGER", "description":"Q1"}
                  ,{ "value":"Q2", "expression":"Tilda.toInt(?,null)", "type":"INTEGER", "description":"Q2"}
                  ,{ "value":"Q3", "expression":"Tilda.toInt(?,null)", "type":"INTEGER", "description":"Q3" }
                  ,{ "value":"Q4"                                                      , "description":"Q4" }
                ]
      }
    ]
 }
```

To create a pivoted view, you must:
* Specify a meaningful name and description for the pivot view. The string "PivotView" in any case format you wish, must end the view name.
* List first all the columns that will form your anchor (here, "formRefnum", "formFillDate", "formUserRefnum" and "formUserEmail").
* Add the aggregates.
  * As per the [[View Columns Syntax|Tilda JSON Syntax: View Columns]], aggregates must be defined last and Tilda will assume a group by for the first non-aggregate columns defined (here, the first 4 forming our anchor).
  * In this example, we only have one aggregate, but multiple ones could be defined as we'll see when we expand this example further below.
  * A trick for single name/value pair pivoting is to simply use MAX or MIN as an aggregate since we know there is only one answer to a given question. Technically, FIRST or LAST (the other 2 aggregates that yield a single value of the same type as the source column) could also be used but may not perform as well. As is always the case with performance, measure what you get.
* Specify a where-clause if applicable. Here, we need to since the Form and FormAnswer tables could technically contain many different types of forms: we have to at least specify the form type we are targeting, in this case 'SAT_01'. Other form types may contain completely different question/field sets. We are also filtering out deleted contents using the auto-generated life-cycle column "deleted" on both Form and FormAnswer.
* Specify joins if applicable. Here, we did not have to specify any explicit joins as Tilda can figure it all out automatically here. You can check out the [[Joins|Tilda JSON Syntax: View Joins]] definition for more details.

Then comes an array of one or more Pivot definitions. The main fields are:
* **on**: The column that will act as the pivot.
* **aggregates**: an array of the aggregate column names (defined in the main view) being used.
  * **name**: the name of the aggregate column
  * **prefix**: a prefix to be used for generated column names
  * **suffix**: a suffix to be used for generated column names
* **values**: an array of value definitions for the pivoted columns
  * **value**: the value of the **on** column to pivot for.
  * **name**: optionally, a base-line name for the generated column. If unspecified, the value will be used.
  * **description**: a text description of the pivoted value
  * **expression**: optionally, you can also define [[Short Expressions|Tilda Short Expressions]] for the pivoted value.
* **interleave**: true|false, false by default, specifying the order in which the columns are generated for the aggregates. If true, the columns will be generated aggregate-first. If false, the default, they will be generated value-first.

:balloon: **NOTE**: Pivoted column names are generated by taking the individual pivot value names cross-producted with the list of aggregates specified with prefix/suffix if provided.
  * Let's assume that we define aggregates=[{name="abc",prefix="a_"}, {name="xyz", prefix="x_"}] respectively and the values "Q1" through "Q4", the system will generate columns "a_Q1", ... , "a_Q4", "x_Q1", .., "x_Q4" if interleave is false (default), or columns "a_Q1", "x_Q1", ... , "a_Q4", "x_Q4" if interleave is true.

:balloon: **NOTE**: If more than one **aggregate** is specified, at least one of **prefix** or **suffix** must be specified to differentiate the generated columns for each aggregate.

:balloon: **NOTE**: Pivoting can specify type transformations to make the final data easier to use in many scenarios, including analytics. In most cases, a flat table of question/answers would use a generic VARCHAR/STRING data type to hold answer values. But when pivoting, you may know that answer X is a date, answer Y is text, and answer Z is an integer.


The SQL generated under the covers should be somewhat self-evident (T in Tilda stands for Transparent but writing a pivoting query is more complex than a straight view) and look like:
```sql
create or replace view TILDATEST.Form_SAT01_PivotView as 
with T as (
-- 'A pivoted view of SAT_01 forms'
select TILDATEST.Form."refnum" as "formRefnum" -- The primary key for this record
     , trim(TILDATEST.Form."fillDateTZ") as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'fillDate'.
     , TILDATEST.Form."fillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.User."refnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.User."email" as "formUserEmail" -- The user's email
     , TILDATEST.FormAnswer."field" as "field" -- question/field id
     , max(TILDATEST.FormAnswer."value") as "value" -- answer value
  from TILDATEST.Form
     inner join TILDATEST.User on TILDATEST.Form."userRefnum" = TILDATEST.User."refnum"
     left  join TILDATEST.FormAnswer on TILDATEST.FormAnswer."formRefnum" = TILDATEST.Form."refnum"
 where (    TILDATEST.Form."type" = 'SAT_01'
        and TILDATEST.Form."deleted" is null
        and TILDATEST.FormAnswer."deleted" is null
       )
   and ( TILDATEST.FormAnswer."field" in ('Q1', 'Q2', 'Q3', 'Q4')
       )
 group by 1, 2, 3, 4, 5, 6
) select "formRefnum" 
       , "formFillDateTZ" 
       , "formFillDate" 
       , "formUserRefnum" 
       , "formUserEmail" 
     , MAX("value") as "value"
     , (Tilda.toInt(MAX("value") filter (where "field"= 'Q1') ,null))::integer as "Q1"
     , (Tilda.toInt(MAX("value") filter (where "field"= 'Q2') ,null))::integer as "Q2"
     , (Tilda.toInt(MAX("value") filter (where "field"= 'Q3') ,null))::integer as "Q3"
     , MAX("value") filter (where "field"= 'Q4')  as "Q4"
from T
     group by 1, 2, 3, 4, 5
;

COMMENT ON VIEW TILDATEST.Form_SAT01_PivotView IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Form_SAT01_PivotView as \nwith T as...';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."formRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''fillDate''.';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."formFillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."formUserRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."formUserEmail" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."Q1" IS E'Q1 (pivot of MAX(TILDATEST.FormAnswer.value) on TILDATEST.FormAnswer.field=''Q1'')';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."Q2" IS E'Q2 (pivot of MAX(TILDATEST.FormAnswer.value) on TILDATEST.FormAnswer.field=''Q2'')';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."Q3" IS E'Q3 (pivot of MAX(TILDATEST.FormAnswer.value) on TILDATEST.FormAnswer.field=''Q3'')';
COMMENT ON COLUMN TILDATEST.Form_SAT01_PivotView."Q4" IS E'Q4 (pivot of MAX(TILDATEST.FormAnswer.value) on TILDATEST.FormAnswer.field=''Q4'')';
```

As you can see, the generated SQL query is not trivial and a lot of performance-related work went into it (CTE, field filtering in the where-clause and filtered aggregates). The "native" pivoting mechanism provided by extensions, and other mechanisms that are query-based have been considered when arriving at the current form. The separate article [[Scalable Pivoting|Scalable Pivoting]] details this work in much more depth. That being said, there are some obvious things to consider regarding performance given this current implementation:
* We are filtering the forms data on "type", so having an index is fairly critical if you are handling large data sets. We have defined it as expected when defining the Form table. This is an application-level decision here.
* The FormAnswer table is likely much larger. If we had 1M SAT_01 forms entered, with 5 questions, the answer table would contain 5M rows. Since it's joined on "formRefnum" and pivoted on "field", an index covering those 2 columns is essential for the view to perform. This is due primarily to the structure of the generated view along with the application's table design.

Structurally, the view is made out of:
* a CTE defining a row-based structure of all the anchor columns, the columns pivoted on, and the aggregates.
  * the column order is significant and creates a datamart-like structure for all required columns (akin to dimensions) and their aggregates (akin to measures).
  * the join is automatically determined as columns extracted are from tables that have foreign keys defined between them. In particular, the framework knows when to do an inner join, and when to do a left join.
  * the where-clause is assembled from whatever was specified for the view, ANDed with a filter for the pivoted values requested.
  * the group-by clause is automatically determined
* an outer query that takes the output of the CTE and does the actual pivoting
  * the final columns are automatically generated as specified
  * Postgres' very convenient and well performing "aggregate filter" feature is used. For other databases, the classic max(case when "field"='Q1' then Tilda.toInt("value") else null end) pattern would be used.
  * the final group-by clause is automatically determined

:balloon: **NOTE**: The "max" trick in the CTE is pretty common when the use case calls for a single name/value pair structure of the question/answer form that we have defined here. The advantage is that performance-wise, it doesn't add much overhead in this case, while remaining general for any other types of aggregates when considering having a one-to-many relationship between the column pivoted on, and multiple values coming from multiple records. For example, you may have a table of hospital visits that have a type and a line of service, and you want to create a pivot with a simple count of the visits across specific types (e.g., ER, Inpatient, Outpatient...) and multiple lines of service (e.g., Obstetrics, ICU...)

As an example of what types of data sets we have looked at in our company, we have dealt with various width (number of columns) and length (number of rows) sizes that although they do not fall in the big-data space, they are nevertheless non trivial.
* Created a pivot table of [[OASIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/HomeHealthQualityInits/Downloads/draft-OASIS-D-Guidance-Manual-7-2-2018.pdf]] assessments covering multiple versions of the spec.
  * 500K assessments
  * 140M question/answer rows
  * 590 distinct questions across multiple versions of the specs
* Created a pivot table of [[HIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/Hospice-Quality-Reporting/Downloads/HIS_Manual_V201.pdf]] assessments covering multiple versions of the spec.
  * 30K assessments
  * 3M question/answer rows
  * 150 distinct questions across multiple versions of the specs 
* Created a pivot table of [[ICC/BWAT|https://www.podiatrytoday.com/blogged/assessing-and-monitoring-wound-progression-bates-jensen-wound-assessment-tool]] wound assessments.
  * 350K assessments
  * 54 distinct questions
  * 6M question/answer rows
* We processed general physical assessments across an entire health system across multiple years into pivot tables.
  * 3M assessments
  * 2000 distinct questions
  * 170M question/answer rows


:balloon: **NOTE**: By the way, Tilda's markup represents about 80 lines of JSON definition and just here in terms of SQL generated and managed, we have about 120 lines of code. That SQL code contains full documentation at the column and table/view level, as well as some fairly complex logic in the pivot view itself. If someone enhanced the form to add a Q5 for example, a single line of JSON would be added to the Tilda pivot definition and the view and docs would be updated accordingly. For larger real-life example where a pivot could include dozens of columns, the payoff increases dramatically.
  * If you then add browsable/searchable HTML documentation and Java code, the power of automation through Tilda is even more dramatic in terms of code automatically generated and managed throughout iterative development cycles.
  * Tilda understands how the view is composed and can intelligently generate more detailed lineage information for pivoted columns.
  * You now have a living, breathing, model. After it's initially deployed, adding that Q5 column will be handled through automated migration during iterative deployment cycles.
  * Finally, with Tilda's [[Realization|Tilda JSON Syntax: View Realization]] feature, such a view can efficiently be written out automatically to a table and maintained as new data is loaded. Automated migration will ensure any updates to the model will be seamless throughout the realization process.

## More concurrent pivoting
As you noticed in the pivoting definition JSON elements, we indicated that you could list multiple aggregates. It may not be obvious at first how useful that becomes. Let's say for example that we now want to work with tests taken by a student where we record the answers, a flag whether the answer was right, and the time it took in milliseconds for the student to answer the question.

Let's review the new table to capture the data for test results:
```javascript
,{ "name": "TestAnswer"
  ,"description": "Test answers"
  ,"columns":[
      { "name":"formRefnum", "sameas":"Form.refnum"                  , "nullable": false, "invariant": true, "description":"The form's refnum" }
     ,{ "name":"questionId", "sameas":"TestQuestionAnswer.questionId", "nullable":false, "description":"Question id" }
     ,{ "name":"answerId"  , "sameas":"TestQuestionAnswer.answerId"  , "nullable":true , "description":"Answer value" }
     ,{ "name":"timeMillis", "type":"INTEGER"                        , "nullable":false, "description":"Time in milliseconds for the time spent answering the question" }
     ,{ "name":"correct"   , "type":"BOOLEAN"                        , "nullable":false, "description":"Whether the answer is correct or not" }
    ]
  ,"primary": { "autogen": true, "keyBatch": 500 }
  ,"foreign": [
      { "name":"Form" ,  "srcColumns":["formRefnum"], "destObject": "Form" }
    ]
  ,"indices": [ 
      { "name":"FormAnswer", "columns":["formRefnum", "questionId"]}
     ,{ "name":"Form"      , "columns":["formRefnum"]              , "orderBy":["questionId"]}
    ]
 }
```

The first thing we want to build is a view to do the pivoting like we did before, but with some extra goodies:
```javascript
,{ "name": "Test_XYZ_PivotView"
  ,"description": "A pivoted view of XYZ forms"
  ,"columns":[
      { "sameas": "Form.refnum"  , "name":"formRefnum"     }
     ,{ "sameas": "Form.fillDate", "name":"formFillDate"   }
     ,{ "sameas": "User.refnum"  , "name":"formUserRefnum" }
     ,{ "sameas": "User.email"   , "name":"formUserEmail"  }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countCorrect"        , "aggregate":"COUNT", "filter":"correct = true"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countIncorrect"      , "aggregate":"COUNT", "filter":"correct = false"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisTotal", "aggregate":"SUM"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisAvg"  , "aggregate":"AVG"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMin"  , "aggregate":"MIN"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMax"  , "aggregate":"MAX"  }
     ,{ "sameas": "TestAnswer.correct"                             , "aggregate":"MIN", "joinOnly":true  }
    ]
  ,"subWhereX":{
      "clause":["    Form.type = 'XYZ'" 
               ,"and Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Only look at XYZ forms and answers that have not been deleted."
                    ]
    }
  ,"pivots":[
      { "on": "TestAnswer.questionId" 
       ,"aggregates":[
           { "name":"correct"      , "suffix":"_correct"    }
          ,{ "name":"timeMillisMax", "suffix":"_timeMillis" }
         ]
       ,"values":[ { "value":"QX", "description":"Question X" }
                  ,{ "value":"QY", "description":"Question Y" }
                  ,{ "value":"QZ", "description":"Question Z" }
                ]
       ,"interleave":true
      }
    ]
 }
```
So what did we do here? We are generating a view with a single row per form where we want
 * The number of correct answers for each form.
 * the number of incorrect answers for each form.
 * The total, avg, min and max of 'timeMillis' for each form.
 * Two columns for the 'timeMills' and 'correct' values for each question listed (i.e., X, Y and Z).

What are the tricks?
 * The order of the columns matter.
   * You must first list your anchor columns: 'formRefnum', 'formFillDate', 'formUserRefnum' and 'formUserEmail'.
   * Then your plain aggregate columns: 'countCorrect', 'countIncorrect', 'timeMillisTotal', 'timeMillisAvg' and 'timeMillisMin'.
   * Then your pivotted aggregate columns: 'timeMillisMax' and 'correct'
 * Note that we named our aggregates in a way that makes them sortable easily. That may be of importance to you if you use external tools that typically show columns in a view or a table alphabetically.
 * Note the use of 'filter' for the "correct" and "incorrect" counts
 * We are pivoting on the last two aggregates:
   * "timeMillisMax" makes sense to have in the final view.
   * The MIN aggregate on "correct" however only makes sense for the pivotting but not in the final view: what is the meaning of having a Min(correct) at the form level (or a MAX for that matter)? It's kind of useless semantically. So we mark that column as "joinOnly" which will not output it in the final view irrespective of whether we actually had any joins (which in this case, we do not).
 * In the resulting view, it'll be nices to see QX_correct, QX_timeMillis and so on rather than QX_correct, QY_correct and so on, so we specified "interleave" to true.
 * Since we are interleaving, it makes more sense in our case to use a suffix definition rather than a prefix. In general, suffixes are a better choice for interleave=true and prefixes are a better choice for interleave=false.

The results from that view would look like:

|formRefnum|formFillDate|formUserRefnum|formUserEmail|countCorrect|countIncorrect|timeMillisTotal|timeMillisAvg|timeMillisMin|timeMillisMax|QX_correct|QX_timeMillis|QY_correct|QY_timeMillis|QZ_correct|QZ_timeMillis|
|---|----------|------|----------|-|-|-----|-----|----|-----|-|----|-|-----|-|-----|
|111|2019-09-03|543567|a@some.com|3|0|30000|10000|5000|15000|1|5000|1|10000|1|15000|
|222|2019-09-03|634568|b@some.com|2|1|21000|7000 |3000|10000|0|3000|1|10000|1|8000 |

The SQL generated under the covers is more complex than previously only because we are doing more complex things now. Still, it should be somewhat evident:
```sql
create or replace view TILDATEST.Test_XYZ_PivotView as 
with T as (
-- 'A pivoted view of XYZ forms'
select TILDATEST.Form."refnum" as "formRefnum" -- The primary key for this record
     , trim(TILDATEST.Form."fillDateTZ") as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'fillDate'.
     , TILDATEST.Form."fillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.User."refnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.User."email" as "formUserEmail" -- The user's email
     , TILDATEST.TestAnswer."questionId" as "questionId" -- Question id
     , count(TILDATEST.TestAnswer."correct") filter(where correct = true) as "countCorrect" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = false) as "countIncorrect" -- Whether the answer is correct or not
     , sum(TILDATEST.TestAnswer."timeMillis") as "timeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , avg(TILDATEST.TestAnswer."timeMillis") as "timeMillisAvg" -- Time in milliseconds for the time spent answering the question
     , min(TILDATEST.TestAnswer."timeMillis") as "timeMillisMin" -- Time in milliseconds for the time spent answering the question
     , max(TILDATEST.TestAnswer."timeMillis") as "timeMillisMax" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Form
     inner join TILDATEST.User on TILDATEST.Form."userRefnum" = TILDATEST.User."refnum"
     left  join TILDATEST.TestAnswer on TILDATEST.TestAnswer."formRefnum" = TILDATEST.Form."refnum"
 where (    TILDATEST.Form."type" = 'XYZ'
        and TILDATEST.Form."deleted" is null
        and TILDATEST.TestAnswer."deleted" is null
       )
   and ( TILDATEST.TestAnswer."questionId" in ('QX', 'QY', 'QZ')
       )
 group by 1, 2, 3, 4, 5, 6
) select "formRefnum" 
       , "formFillDateTZ" 
       , "formFillDate" 
       , "formUserRefnum" 
       , "formUserEmail" 
     , SUM("countCorrect") as "countCorrect"
     , SUM("countIncorrect") as "countIncorrect"
     , SUM("timeMillisTotal") as "timeMillisTotal"
     , AVG("timeMillisAvg") as "timeMillisAvg"
     , MIN("timeMillisMin") as "timeMillisMin"
     , MAX("timeMillisMax") as "timeMillisMax"
     , MIN("correct") as "correct"
     , MIN("correct") filter (where "questionId"= 'QX')  as "QX_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QX')  as "QX_timeMillis"
     , MIN("correct") filter (where "questionId"= 'QY')  as "QY_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QY')  as "QY_timeMillis"
     , MIN("correct") filter (where "questionId"= 'QZ')  as "QZ_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QZ')  as "QZ_timeMillis"
from T
     group by 1, 2, 3, 4, 5
;


COMMENT ON VIEW TILDATEST.Test_XYZ_PivotView IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_XYZ_PivotView as \nwith T as ...';

COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''fillDate''.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formFillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formUserRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formUserEmail" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."countCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."countIncorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QX_correct" IS E'Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QX'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QY_correct" IS E'Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QY'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QZ_correct" IS E'Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QZ'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QX_timeMillis" IS E'Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QX'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QY_timeMillis" IS E'Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QY'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QZ_timeMillis" IS E'Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QZ'')';
```

Structurally, the view is identical to what we had for the simpler example. The main differences are due to the fact thay we are using more varried aggregates:
 * Understand that in the first layer of the view (the CTE), the aggregates only execute over a single value since we have a single row per question in the data source.
 * The framework is smart enough to now for example that if we did a COUNT in the CTE, we should to a SUM in the final view.

Another interesting view we'd want to create over this data is to aggregate information over all tests:
```javascript
 { "name": "Test_View"
  ,"description": "A view of aggregate stats over all forms"
  ,"columns":[
      { "sameas": "Form.type"    }
     ,{ "sameas": "Form.refnum"  , "name":"testCount"   , "aggregate":"COUNT", "distinct":true }
     ,{ "sameas": "Form.fillDate", "name":"testFirst"   , "aggregate":"MIN"   }
     ,{ "sameas": "Form.fillDate", "name":"testLast"    , "aggregate":"LAST"  }
     ,{ "sameas": "User.refnum"  , "name":"userCount"   , "aggregate":"COUNT", "distinct":true }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCount"          , "aggregate":"COUNT"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCountCorrect"   , "aggregate":"COUNT", "filter":"correct = true"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCountIncorrect" , "aggregate":"COUNT", "filter":"correct = false"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisTotal", "aggregate":"SUM"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisAvg"  , "aggregate":"AVG"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMin"  , "aggregate":"MIN"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMax"  , "aggregate":"MAX"  }
    ]
  ,"subWhereX":{
      "clause":["    Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Look at all forms and answers that have not been deleted."
                    ]
    }
 }      
```
To note:
  * We use "distinct" for the counts of forms and users since the data this view encompasses has a grain down to a single question/answer row.
  * The COUNT on "correct" to count the total number of answers may seem counter intuitive, but COUNT(someCol) is the same as count(*) if that column has no null values. We could as easily have sone a COUNT on FormAnswer.refnum which would have been more intuitive, but not serve as a good example for a common trick.
```javascript
  ,{ "sameas": "TestAnswer.refnum"    , "name":"answerCount"          , "aggregate":"COUNT"   }
```

which would generate the following SQL:

```sql
create or replace view TILDATEST.Test_View as 
-- 'A view of aggregate stats over all forms'
select TILDATEST.Form."type" as "type" -- Form template type
     , count(distinct TILDATEST.Form."refnum") as "testCount" -- The primary key for this record
     , min(TILDATEST.Form."fillDate") as "testFirst" -- The date the form was filled
     , last(TILDATEST.Form."fillDate") as "testLast" -- The date the form was filled
     , count(distinct TILDATEST.User."refnum") as "userCount" -- The primary key for this record
     , count(TILDATEST.TestAnswer."correct") as "answerCount" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = true) as "answerCountCorrect" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = false) as "answerCountIncorrect" -- Whether the answer is correct or not
     , sum(TILDATEST.TestAnswer."timeMillis") as "timeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , avg(TILDATEST.TestAnswer."timeMillis") as "timeMillisAvg" -- Time in milliseconds for the time spent answering the question
     , min(TILDATEST.TestAnswer."timeMillis") as "timeMillisMin" -- Time in milliseconds for the time spent answering the question
     , max(TILDATEST.TestAnswer."timeMillis") as "timeMillisMax" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Form
     inner join TILDATEST.User on TILDATEST.Form."userRefnum" = TILDATEST.User."refnum"
     left  join TILDATEST.TestAnswer on TILDATEST.TestAnswer."formRefnum" = TILDATEST.Form."refnum"
 where (    TILDATEST.Form."deleted" is null
        and TILDATEST.TestAnswer."deleted" is null
       )
     group by 1
;


COMMENT ON VIEW TILDATEST.Test_View IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_View as...';

COMMENT ON COLUMN TILDATEST.Test_View."type" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_View."testCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."testFirst" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."testLast" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."userCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."answerCount" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountIncorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMax" IS E'Time in milliseconds for the time spent answering the question';
```

That example is much simpler than the previous Pivot example but highlights again the simplicity of defining what you want and letting Tilda do the rest.

As an exercise to the reader, you can do a lot of creative work here in terms of analytics, for example:
 - What are the easiest and most difficult questions in terms of the number of correct answers overall?
 - What are the questions people spend the most or least amount of time on?
 - What are the most and least poopular tests in terms of the number of times they were taken?
 - Who are the users who took the most tests?
 - Who are the users who took tests more than once?
 - Which tests are taken most often by the same users?

If you can aggregate it and/or pivot it, you can find all of that out.

:balloon: **NOTE**: By the way, that extra Tilda JSON markup for TestAnswer, Test_XYZ_PivotView and Test_View added an extra 80 lines. That generated an extra 130 lines of SQL and comments. Of course, we are focusing on the SQL/Schema management aspects of Tilda and under the covers, many more assets such as Java, JavaScript and documentation is generated as we'll see in a follow up tutorial.

:balloon: **NOTE**: You may think that 80 Vs 120 is not such a big deal, but at scale it counts. Most importantly though, you have a living breathing model, and as you iterate through your development work, adding new columns, new pivots, new aggregates becomes trivial, and Tilda handles everything else, including automated migration and documentation. Migration in particular can be nasty with views since managing depencies can become quite complex and creating migration scripts impractical at scale.

## Realization and Refills
One issue with Pivot tables, or any complex view for that matter, is that they tend to be slow if you are dealing with more complex joins and millions of records. So how do we deal with this? View materialization is an answer most databases have implemented. In analytical environments where data may not change all the time, view materialization is a very good answer. If you are not familiar, materializing a view is as if the database dumped the contents of the view into a table. Fully denormalized, and without any joins, accessing that table becomes MUCH faster in MOST cases. At a high level, it's functionally equivalent to doing
```sql
create table X as select * from X_view
```
Of course, databases provide some automation, and maintenance etc... so that view materialization is often better than the quick and dirty SQL above. However, is some analytical cases, it might not be the best answer:
 * A view ay be rather complex and refreshing the materialized table under the covers may not be trivial, sometimes requiring the entire view to be recomputed.
 * The resulting underlying table loses many of the semantics from the tables that made up the view such as foreign keys, indices and so on.
 * Sometimes, you know the data better and could do a materialization better.

With Tilda, we encourage the creation of views as they are ideal to encapsulate concepts and/or transformations on your data. This is important because Tilda can be used in environments where some ETL (Extract Transform Load) processes are implemented. Tilda IS NOT an ETL tool, but some simpler view-level transformations, formulas and features like Realization, can often lighten the load on the amount of ETL work you may have to do.

 >  Making liberal use of views is a key aspect of good SQL database design. Views allow you to encapsulate the
 >  details of the structure of your tables, which might change as your application evolves, behind consistent
 >  interfaces.
 >
 >  – PostgreSQL Documentation - Advanced Features - Views

Tilda has a feature called "Realization" (to make it close to, but different from the term "Materialization") that helps make the process more efficient, especially at scale. It allows to dump the contents of a view into a target table but do this so that:
 - The semantics of your choice from the underlying tables are "ported" to the target table.
 - The process can be customized (in limited ways today) to, for example, implement incremental updates which are critical for scalability.
 - The target table exists implicitly in the Tilda model which makes further views or other contructs possible on top of a performing version of the data.

The process of realizing a view is called a "refill". So let's take our Test_XYZ_PivotView definition and add realization to it:
 - We have one row per Form, so formRefnum is the grain for this table and can be made its PK
 - We can create indices over users as well
 - We can re-declare all the relevant FK

```javascript
,{ "name": "Test_XYZ_PivotView"
  ,"description": "A pivoted view of XYZ forms"
  ,"columns":[
      { "sameas": "Form.refnum"  , "name":"formRefnum"     }
     ,{ "sameas": "Form.type"    , "name":"formType"       }
     ,{ "sameas": "Form.fillDate", "name":"formFillDate"   }
     ,{ "sameas": "User.refnum"  , "name":"formUserRefnum" }
     ,{ "sameas": "User.email"   , "name":"formUserEmail"  }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countCorrect"        , "aggregate":"COUNT", "filter":"correct = true"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countIncorrect"      , "aggregate":"COUNT", "filter":"correct = false"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisTotal", "aggregate":"SUM"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisAvg"  , "aggregate":"AVG"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMin"  , "aggregate":"MIN"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMax"  , "aggregate":"MAX"  }
     ,{ "sameas": "TestAnswer.correct"                             , "aggregate":"MIN", "joinOnly":true  }
    ]
  ,"subWhereX":{
      "clause":["    Form.type = 'XYZ'" 
               ,"and Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Only look at XYZ forms and answers that have not been deleted."
                    ]
    }
  ,"pivots":[
      { "on": "TestAnswer.questionId" 
       ,"aggregates":[
           { "name":"correct"      , "suffix":"_correct"    }
          ,{ "name":"timeMillisMax", "suffix":"_timeMillis" }
         ]
       ,"values":[ { "value":"QX", "description":"Question X" }
                  ,{ "value":"QY", "description":"Question Y" }
                  ,{ "value":"QZ", "description":"Question Z" }
                ]
       ,"interleave":true
      }
    ]
  ,"realize":{
       "primary":{ "columns":["formRefnum"] }
      ,"foreign":[
          { "name":"Form" ,  "srcColumns":["formRefnum"    ], "destObject": "Form" }
         ,{ "name":"User"  , "srcColumns":["formUserRefnum"], "destObject": "User" }
        ]
      ,"indices":[
          { "name":"User", "columns":["formUserRefnum"], "orderBy":["formFillDate desc"] }
         ,{ "name":"Type", "columns":["formType"      ], "orderBy":["formFillDate desc"] }
        ]
    }
 }
```

The fields are:
 * **name**: An optional name for the target table. If not provided, the name of the view will be used where the "View" or "PivotView" suffixes will be replaced by "Realized".
 * **primary**: Defines a primary key, if applicable. 
 * **foreign**: Defines one or more foreign keys, if applicable. 
 * **indices**: Defines one or more indices, if applicable. 
 * **upsert**: Define the columns used for tracking the last time data was touched or deleted in order to support incremental realization.
    * **upsertTS**: One or more timestamp columns (LEAST will be used) that would indicate data has been updated.
    * **deleteTS**: A timestamp columns that would indicate data has been marked for deletion.

:balloon: **NOTE**: There were a lot of heated conversations around whether the realized table should be allowed a custom name. On the one hand, enforcing "Realized" on the target table name proved to be a good thing as people looking at the schema know exactly how they work, could look up their corresponding view without having to look at docs. On the other hand, we faced a few scenarios where the target table was intended for users outside of our group who dictated the names of the tables they wanted to look at. One way would have been to simple create a .* view over the realized table, but that seemed like a weird thing to do (i.e., a view generates a table which we then re-wrap into a view). In the end, too many customers of the data we were preparing requested that feature.

:balloon: **NOTE**: The "upsert" feature is still being worked on with no ETA as of Sept 2019. The information above is therefore tentative and will be updated when the feature lands. In the meantime, Realization processes, i.e. Refills, go over the entire data from the View and is therefore not incremental.
  * **THIS IS RECOGNIZED AS AN ISSUE AND A KEY FEATURE TO MAKE REALIZATION TRULY SCALABLE**.
  * In the project mentioned above, we pivotted 590 columns over 500K assessments and 140M question/answers for the [[OASIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/HomeHealthQualityInits/Downloads/draft-OASIS-D-Guidance-Manual-7-2-2018.pdf]] spec.
    * That pivotting view took about 15mn to realize nightly on a system with 32GB memory, 16 cores and SSDs.
    * Postgres is also quite efficient with views so we are able to realize multiple pivot tables concurrently: The HIS, OASIS, ICC and Physical Assessment example mentioned above above concurrently take under 20mn altogether, which was very acceptable for this project where the ETL is run nightly.
    * A prototype implementation of the upsert version of realization takes < 1mn assuming about 2.5K assessments are created every day, 7.5K are modified, and low 100's are deleted.

The realization will create and maintain 2 assets:
- A definition for a new table both for the database, as well as in-memory for the application (as if you had manually created such a table in the Tilda JSON). In this case, we didn't specify a name, so the table is named automatically to Test_XYZ_Realized.
- A database function to do the "refill" (i.e., realize the view): Refill_Test_XYZ_Realized().

```sql
create table if not exists TILDATEST.Test_XYZ_Realized -- Realized table for view TILDATEST.Test_XYZ_PivotView: A pivoted view of XYZ forms
 (  "formRefnum"       bigint            not null   -- The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formRefnum)
  , "formType"         varchar(40)                  -- Form template type (from TILDATEST.Test_XYZ_PivotView.formType)
  , "formFillDateTZ"   varchar(10)                  -- Generated helper column to hold the time zone ID for 'formFillDate'. (from TILDATEST.Test_XYZ_PivotView.formFillDateTZ)
  , "formFillDate"     timestamptz                  -- The date the form was filled (from TILDATEST.Test_XYZ_PivotView.formFillDate)
  , "formUserRefnum"   bigint                       -- The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formUserRefnum)
  , "formUserEmail"    varchar(255)                 -- The user's email (from TILDATEST.Test_XYZ_PivotView.formUserEmail)
  , "countCorrect"     bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countCorrect)
  , "countIncorrect"   bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countIncorrect)
  , "timeMillisTotal"  bigint                       -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisTotal)
  , "timeMillisAvg"    double precision             -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisAvg)
  , "timeMillisMin"    integer                      -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisMin)
  , "QX_correct"       boolean                      -- Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QX') (from TILDATEST.Test_XYZ_PivotView.QX_correct)
  , "QX_timeMillis"    integer                      -- Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QX') (from TILDATEST.Test_XYZ_PivotView.QX_timeMillis)
  , "QY_correct"       boolean                      -- Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QY') (from TILDATEST.Test_XYZ_PivotView.QY_correct)
  , "QY_timeMillis"    integer                      -- Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QY') (from TILDATEST.Test_XYZ_PivotView.QY_timeMillis)
  , "QZ_correct"       boolean                      -- Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QZ') (from TILDATEST.Test_XYZ_PivotView.QZ_correct)
  , "QZ_timeMillis"    integer                      -- Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QZ') (from TILDATEST.Test_XYZ_PivotView.QZ_timeMillis)
  , PRIMARY KEY("formRefnum")
  , CONSTRAINT fk_Test_XYZ_Realized_Form FOREIGN KEY ("formRefnum") REFERENCES TILDATEST.Form ON DELETE restrict ON UPDATE cascade
  , CONSTRAINT fk_Test_XYZ_Realized_User FOREIGN KEY ("formUserRefnum") REFERENCES TILDATEST.User ON DELETE restrict ON UPDATE cascade
 );
COMMENT ON TABLE TILDATEST.Test_XYZ_Realized IS E'Realized table for view TILDATEST.Test_XYZ_PivotView: A pivoted view of XYZ forms';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formType" IS E'Form template type (from TILDATEST.Test_XYZ_PivotView.formType)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''formFillDate''. (from TILDATEST.Test_XYZ_PivotView.formFillDateTZ)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formFillDate" IS E'The date the form was filled (from TILDATEST.Test_XYZ_PivotView.formFillDate)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formUserRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formUserRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formUserEmail" IS E'The user''s email (from TILDATEST.Test_XYZ_PivotView.formUserEmail)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."countCorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countCorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."countIncorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countIncorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisTotal)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisAvg)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisMin)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QX_correct" IS E'Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QX'') (from TILDATEST.Test_XYZ_PivotView.QX_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QX_timeMillis" IS E'Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QX'') (from TILDATEST.Test_XYZ_PivotView.QX_timeMillis)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QY_correct" IS E'Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QY'') (from TILDATEST.Test_XYZ_PivotView.QY_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QY_timeMillis" IS E'Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QY'') (from TILDATEST.Test_XYZ_PivotView.QY_timeMillis)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QZ_correct" IS E'Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QZ'') (from TILDATEST.Test_XYZ_PivotView.QZ_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QZ_timeMillis" IS E'Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QZ'') (from TILDATEST.Test_XYZ_PivotView.QZ_timeMillis)';
CREATE INDEX IF NOT EXISTS Test_XYZ_Realized_User ON TILDATEST.Test_XYZ_Realized ("formUserRefnum", "formFillDate" DESC);
CREATE INDEX IF NOT EXISTS Test_XYZ_Realized_Type ON TILDATEST.Test_XYZ_Realized ("formType", "formFillDate" DESC);


DROP FUNCTION IF EXISTS TILDATEST.Refill_Test_XYZ_Realized();
CREATE OR REPLACE FUNCTION TILDATEST.Refill_Test_XYZ_Realized()
 RETURNS boolean AS $$
BEGIN
  TRUNCATE TILDATEST.Test_XYZ_Realized;
  INSERT INTO TILDATEST.Test_XYZ_Realized ("formRefnum", "formType", "formFillDateTZ", "formFillDate", "formUserRefnum", "formUserEmail", "countCorrect", "countIncorrect", "timeMillisTotal", "timeMillisAvg", "timeMillisMin", "QX_correct", "QX_timeMillis", "QY_correct", "QY_timeMillis", "QZ_correct", "QZ_timeMillis")
     SELECT /*genRealizedColumnList*/"formRefnum" -- COLUMN
          ,"formType" -- COLUMN
          ,"formFillDateTZ" -- COLUMN
          ,"formFillDate" -- COLUMN
          ,"formUserRefnum" -- COLUMN
          ,"formUserEmail" -- COLUMN
          ,"countCorrect" -- COLUMN
          ,"countIncorrect" -- COLUMN
          ,"timeMillisTotal" -- COLUMN
          ,"timeMillisAvg" -- COLUMN
          ,"timeMillisMin" -- COLUMN
          , "QX_correct" -- PIVOT COLUMN
          , "QX_timeMillis" -- PIVOT COLUMN
          , "QY_correct" -- PIVOT COLUMN
          , "QY_timeMillis" -- PIVOT COLUMN
          , "QZ_correct" -- PIVOT COLUMN
          , "QZ_timeMillis" -- PIVOT COLUMN
     FROM TILDATEST.Test_XYZ_PivotView;
  ANALYZE TILDATEST.Test_XYZ_Realized;
  return true;
END; $$
LANGUAGE PLPGSQL;
```

As usual, the SQL should be pretty self-explanatory, including the Refill function which simply truncates the table, inserts into the table select * from the view, and then runs analyze. In the near future, if incremental processing is specified with the "upsert" element, more complex and different code will be generated.

:balloon: **NOTE**: An interesting problem to solve is about what happens if a view is created over another view that is realized. For example, let's say you have V1 as a simple view that is realized. Then you define V2, use V1, and realize V2. It would be silly to have V2's refill not take advantage of V1's refill. To achieve this, Tilda maintains a separate hierarchy of views which substitute the appropriate realized table when applicable. Those views exist in a separate schema, are used by the refill functions and are maintained/migrated automatically by Tilda. Those views shouldn't be used ever directly and there are discussions about eliminating them altogether for a simpler implementation.
```
X_View
   TableA
   TableB
   TableC
--> X_Realized
--> Refill_X_Realizes uses X_View

Y_View
   X_View
   TableY
   TableZ
--> Y_Realized
--> Y_R
     X_Realized
     TableY
     TableZ
---> Refill_Y_Realized uses Y_R
```

## Formulas
If you can get simple logic implemented in the database, then you should for a variety of reasons, in particular, centralization of logic and performance. An example of that are alculations you need to be performed on data that can be embedded in views instead of living somewhere else (e.g., application code, APIs or ETL logic). Surprisingly, the threshold where such logic becomes too complicated to be managed in the database is pretty high!

Formulas in Tilda are very powerful and offer many advantages:
 * Package nuggets of calculations as part of a view definition
 * Fully exploit the power of your underlying database functionality
 * Centralize calculations in the database for reuse across any client
 * Removes logic from more complex system such as ETL, APIs or application code
 * Help from the Tilda compiler in managing complexity including validation and composition.
 * Self documenation as in, the code is the documentation and the documentation is the code.
 * Automated migration

Let's expand on the example we started where we collect test data from users. With Test_XYZ_PivotView and Test_View, we would like to implement some additional fun things:
 * Implement a simple flag whether the user passed the test if they answered at least 2 out of the 3 questions.
 * Implement a flag whether a user took the test in a time above or below the average time taken by users on average for the test.
 * Implement a flag whether passing the test is considered challenging if only half of less of the questions across all tests have been answered correctly.

To do this, we have to do the following:
  * Join our two views so we can have test-level aggregates to compare with vs individual user tests
  * Implement a formula to calculate the "isPassed" flag
  * Implement a formula to calculate the "tookLongerThanAverage"
  * Implement a formula that reuses "isPassed" to calculate "wasChallenging"

The first of these should be fairly straightforward at this time:
```javascript
,{ "name": "Test_XYZ_Analytics_View"
  ,"description": "A view of XYZ forms with analytics"
  ,"columns":[
      { "sameas": "Test_XYZ_PivotView.formRefnum"      }
     ,{ "sameas": "Test_XYZ_PivotView.formType"        }
     ,{ "sameas": "Test_XYZ_PivotView.formFillDate"    }
     ,{ "sameas": "Test_XYZ_PivotView.formUserRefnum"  }
     ,{ "sameas": "Test_XYZ_PivotView.formUserEmail"   }
     ,{ "sameas": "Test_XYZ_PivotView.countCorrect"    , "name":"formCountCorrect"    }
     ,{ "sameas": "Test_XYZ_PivotView.timeMillisTotal" , "name":"formTimeMillisTotal" }
     ,{ "sameas": "Test_View.testCount"                }
     ,{ "sameas": "Test_View.answerCountCorrect"       , "name":"testAnswerCountCorrect" }
     ,{ "sameas": "Test_View.timeMillisAvg"            , "name":"testTimeMillisAvg"      }
     
    ]
  ,"joins": [
      { "object": "Test_View"
      , "joinType": "INNER"
      , "on": [ { "db":"*", "clause":"Test_View.\"type\" = Test_XYZ_PivotView.\"formType\"" }
              ]
      }
    ]
 }
```

The only new thing that we haven't done before is add an explicit "join": while joining views, the Tilda compiler won't necessarily know how you need to join things for your needs and as such, you'll need to specify that yourself. In our case here, we want to join on the Form types. Because Test_XYZ_PivotView already filters for 'XYZ' tests only, we don't need to further specify that for Test_View or this combined view.

Next, let's work on our 3 formulas:
  * **isPassed**: we need to calculate if "formCountCorrect" >= 2.
  * **tookLongerThanAverage**: we need to calculate if "formTimeMillisTotal" > "testTimeMillisAvg"
  * **wasChallenging**: we need to calculate if "isPassed"=1 AND "testAnswerCountCorrect" < "testCount"*3/2
```javascript
 ,"formulaColumns":[
     { "name": "isPassed"
      ,"type": "INTEGER"
      ,"formula":[ 
          "formCountCorrect >= 2"
        ]
      ,"title": "Test Passed"
      ,"description":[
          "Whether the test was passed or not by answering at least 2 out of the 3 questions."
        ]
     }
    ,{ "name": "tookLongerThanAverage"
      ,"type": "INTEGER"
      ,"formula":[ 
          "formTimeMillisTotal > testTimeMillisAvg"
        ]
      ,"title": "Test Took Longer Than Average"
      ,"description":[
          "Whether the test took longer that the average time spent across all tests."
        ]
     }
    ,{ "name": "wasChallenging"
      ,"type": "INTEGER"
      ,"formula":[ 
          "    isPassed=1"
         ,"AND testAnswerCountCorrect < testCount*3/2"
        ]
      ,"title": "Test Was Challenging"
      ,"description":[
          "Whether the test was challenging in that:<LI>"
         ,"  <LI>it was passed,</LI>"
         ,"  <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>"
         ,"</UL>"
        ]
      ,"values":[
           { "value":"0", "description":"The test was not challenging" }
          ,{ "value":"1", "description":"The test was challenging" }
        ]
     }
   ]
```

The elements are:
  * **name**: The mandatory name of the formula that will result in a column definition, so the regular [[Tilda Naming Convention|Tilda Naming Convention]] applies.
  * **measure**: true|false, optional, false by default. Whether the formula is considered a measure. If specified to true, some additional meta-data will be generated to support querying measure information at the database level.
  * **formula**: An array of string defining the formula in plain SQL as per any syntax your database allows as part of a view column definition. Note that columns referenced do not need to be quoted.
  * **title**: The mandatory title for the formula.
  * **description**: The mandatory array of strings for a possibly multi-line description of the formula.
  * **values**: An optional list of values defining the expected outcomes of the formula if enumerated, i.e., a count for example is a value, but a flag often is null, 0 or 1, which means its values are explicitly enumated. This is optional and is used to support documentation where a formula's possible values can be enumerated.

:balloon: **NOTE**: A formula's description can include HTML tags for formatting in the final generated HTML documentation. Tilda doesn't check if that HTML is valid or not.

:balloon: **NOTE**: A formula's implementation is not explicitly checked by Tilda at build-time (during Gen) since it's open to any syntax supported by the underlying database. As such, it is only checked during Migration when the formula is incorporated into the view and the view is declared in the database. Tilda defines a few common database utility functions (see [[Common Helper Database Functions|Tilda Common Helper Database Functions]]).

:balloon: **NOTE**: Most formulas we have seen are somewhat simple, like the examples above. That being said, it's possible to write a formula that makes a view significantly more expensive, for example, something calling a stored procedure that runs multiple querries, or even a non-optimized sub-select. As always, check your performance for the generated view and optimize as needed.

The SQL generated, once again should be rather straightforward:
```sql
create or replace view TILDATEST.Test_XYZ_Analytics_View as 
select /*DoFormulasSuperView*/
       "formRefnum" -- COLUMN
     , "formType" -- COLUMN
     , "formFillDateTZ" -- COLUMN
     , "formFillDate" -- COLUMN
     , "formUserRefnum" -- COLUMN
     , "formUserEmail" -- COLUMN
     , "formCountCorrect" -- COLUMN
     , "formTimeMillisTotal" -- COLUMN
     , "testCount" -- COLUMN
     , "testAnswerCountCorrect" -- COLUMN
     , "testTimeMillisAvg" -- COLUMN
     -- Whether the test was passed or not by answering at least 2 out of the 3 questions.
     , (coalesce("formCountCorrect", 0) >= 2)::integer as "isPassed"
     -- Whether the test took longer that the average time spent across all tests.
     , (coalesce("formTimeMillisTotal", 0) > coalesce("testTimeMillisAvg", 0))::integer as "tookLongerThanAverage"
     -- Whether the test was challenging in that:<LI>
     --   <LI>it was passed,</LI>
     --   <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>
     -- </UL>
     , ((coalesce("formCountCorrect", 0) >= 2)::integer=1 AND coalesce("testAnswerCountCorrect", 0) < coalesce("testCount", 0)*3/2)::integer as "wasChallenging"

 from (
-- 'A view of XYZ forms with analytics'
select TILDATEST.Test_XYZ_PivotView."formRefnum" as "formRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_PivotView."formType" as "formType" -- Form template type
     , TILDATEST.Test_XYZ_PivotView."formFillDateTZ" as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'formFillDate'.
     , TILDATEST.Test_XYZ_PivotView."formFillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.Test_XYZ_PivotView."formUserRefnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_PivotView."formUserEmail" as "formUserEmail" -- The user's email
     , TILDATEST.Test_XYZ_PivotView."countCorrect" as "formCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_XYZ_PivotView."timeMillisTotal" as "formTimeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , TILDATEST.Test_View."testCount" as "testCount" -- The primary key for this record
     , TILDATEST.Test_View."answerCountCorrect" as "testAnswerCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_View."timeMillisAvg" as "testTimeMillisAvg" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Test_XYZ_PivotView
     inner join TILDATEST.Test_View on Test_View."type" = Test_XYZ_PivotView."formType"

      ) as T
;

COMMENT ON VIEW TILDATEST.Test_XYZ_Analytics_View IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_XYZ_Analytics_View as ...';

COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formType" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''formFillDate''.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formFillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formUserRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formUserEmail" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formTimeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testAnswerCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testTimeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."isPassed" IS E'The calculated formula: Whether the test was passed or not by answering at least 2 out of the 3 questions.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."tookLongerThanAverage" IS E'The calculated formula: Whether the test took longer that the average time spent across all tests.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."wasChallenging" IS E'The calculated formula: Whether the test was challenging in that:<LI>\n  <LI>it was passed,</LI>\n  <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>\n</UL>';
```

Again, this should be straightforward to understand. Each formula is tracked as a view column, and validation, migration and documentation are automated. The only tricks are:
 * The columns used in the formulas, if they match any of the known columns from the tables and subviews used, will be escaped. If you were to embed a subselect for example to another query, you will want to quote identifiers as appropriate.
 * The compiler knows that you can convert a boolean (the type of the expression) to an integer, and since the formula was defined as an Integer, the generated code does that automatically (using Postgres :: type conversation notation).

Last but not least, we always have to think about performance. As you may have noted, we are joining the 2 views together and we have an index on Type for the Form table. So things should be OK. However, we realized Test_XYZ_PivotView but not Test_View nor Test_XYZ_Analytics_View.

Let's do that for completeness here... Both Test_XYZ_PivotView and Test_View are fairly fundamental datasets upon which a lot of analysis could be performed, so realizing those 2 makes sense. As for Test_XYZ_Analytics_View, it's where we have interesting knowledge now and therefore, likely to be a data source for other analytics processes (a tableau report, exporting the data to a CSV for offline analysis in an environment like SAS or R maybe...). The Tilda realize segments are:
```javascript
--------------------------------------------------------------------------------------------------
-- Test_XYZ_PivotView 
--------------------------------------------------------------------------------------------------
  ,"realize":{
       "primary":{ "columns":["formRefnum"] }
      ,"foreign":[
          { "name":"Form" ,  "srcColumns":["formRefnum"    ], "destObject": "Form" }
         ,{ "name":"User"  , "srcColumns":["formUserRefnum"], "destObject": "User" }
        ]
      ,"indices":[
          { "name":"User", "columns":["formUserRefnum"], "orderBy":["formFillDate desc"] }
         ,{ "name":"Type", "columns":["formType"      ], "orderBy":["formFillDate desc"] }
        ]
    }


--------------------------------------------------------------------------------------------------
-- Test_View 
--------------------------------------------------------------------------------------------------
  ,"realize":{
       "primary":{ "columns":["type"] }
    }
 

--------------------------------------------------------------------------------------------------
-- Test_XYZ_Analytics_View
--------------------------------------------------------------------------------------------------
 ,"realize":{
       "primary":{ "columns":["formRefnum"] }
      ,"foreign":[
          { "name":"Form" ,  "srcColumns":["formRefnum"    ], "destObject": "Form" }
         ,{ "name":"User"  , "srcColumns":["formUserRefnum"], "destObject": "User" }
        ]
      ,"indices":[
          { "name":"User", "columns":["formUserRefnum"], "orderBy":["formFillDate desc"] }
         ,{ "name":"Type", "columns":["formType"      ], "orderBy":["formFillDate desc"] }
        ]
    }
```

Test_XYZ_PivotView and Test_XYZ_Analytics_View are similar in that they share the same grain (formRefnum) and similar columns (userRefnum...). As such, their realize sections are pretty much identical. As for Test_View, it's a fairly simple construct (akin to a Fact table in a data warehouse) where we accumulated some measures per form type, so the realize section is trivial.

Finally, as discussed previously, something interesting happens when you layer multiple views that are realized: a parallel hierarchy is created of equivalent views that go against their realized dependencies. Since Test_XYZ_Analytics_View is (1) realized and (2) reuses other realized views, a _R parallel view will be generated:
```sql
create or replace view TILDATMP.TILDATEST_Test_XYZ_Analytics_View_R as 
select /*DoFormulasSuperView*/
"formRefnum" -- COLUMN
     , "formType" -- COLUMN
     , "formFillDateTZ" -- COLUMN
     , "formFillDate" -- COLUMN
     , "formUserRefnum" -- COLUMN
     , "formUserEmail" -- COLUMN
     , "formCountCorrect" -- COLUMN
     , "formTimeMillisTotal" -- COLUMN
     , "testCount" -- COLUMN
     , "testAnswerCountCorrect" -- COLUMN
     , "testTimeMillisAvg" -- COLUMN
     -- Whether the test was passed or not by answering at least 2 out of the 3 questions.
     , (coalesce("formCountCorrect", 0) >= 2)::integer as "isPassed"
     -- Whether the test took longer that the average time spent across all tests.
     , (coalesce("formTimeMillisTotal", 0) > coalesce("testTimeMillisAvg", 0))::integer as "tookLongerThanAverage"
     -- Whether the test was challenging in that:<LI>
     --   <LI>it was passed,</LI>
     --   <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>
     -- </UL>
     , ((coalesce("formCountCorrect", 0) >= 2)::integer=1 AND coalesce("testAnswerCountCorrect", 0) < coalesce("testCount", 0)*3/2)::integer as "wasChallenging"

 from (
-- 'A view of XYZ forms with analytics'
select TILDATEST.Test_XYZ_Realized."formRefnum" as "formRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_Realized."formType" as "formType" -- Form template type
     , TILDATEST.Test_XYZ_Realized."formFillDateTZ" as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'formFillDate'.
     , TILDATEST.Test_XYZ_Realized."formFillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.Test_XYZ_Realized."formUserRefnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_Realized."formUserEmail" as "formUserEmail" -- The user's email
     , TILDATEST.Test_XYZ_Realized."countCorrect" as "formCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_XYZ_Realized."timeMillisTotal" as "formTimeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , TILDATEST.Test_Realized."testCount" as "testCount" -- The primary key for this record
     , TILDATEST.Test_Realized."answerCountCorrect" as "testAnswerCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_Realized."timeMillisAvg" as "testTimeMillisAvg" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Test_XYZ_Realized
     inner join TILDATEST.Test_Realized on Test_Realized."type" = Test_XYZ_Realized."formType"

      ) as T
-- Realized as /*genRealizedColumnList*/"formRefnum" -- COLUMN ,"formType" -- COLUMN ,"formFillDateTZ" -- COLUMN ,"formFillDate" -- COLUMN ,"formUserRefnum" -- COLUMN ,"formUserEmail" -- COLUMN ,"formCountCorrect" -- COLUMN ,"formTimeMillisTotal" -- COLUMN ,"testCount" -- COLUMN ,"testAnswerCountCorrect" -- COLUMN ,"testTimeMillisAvg" -- COLUMN ,"isPassed" -- FORMULA ,"tookLongerThanAverage" -- FORMULA ,"wasChallenging" -- FORMULA
;
```
It is somewhat similar to Test_XYZ_Analytics_View in terms of the columns defined, but the structure is quite different:
 * The view is generated in the TILDATMP schema and should never be used directly.
 * Instead of joining and using the sub-views Test_XYZ_PivotView and Test_View, it uses the realized tables Test_XYZ_Realized and Test_Realized.
 * A sub-query is created to wrap what would have been the original selects from the views, and joins.
 * Because all the columns have been pre-computed in the realized tables, the SQL fragments for aggregates, pivoting and formulas have disappeared inside the sub-query in favor of reusing the columns from the realized tables directly.

The expectation is that performance is much improved. To Refill the lot, you'd execute in order:
```sql
select Refill_Test_XYZ_Realized();
select Refill_Test_Realized();
select TILDATEST.Refill_Test_XYZ_Analytics_Realized();
```
The order is important in the sense that Test_XYZ and Test must be refilled first before Refill_Test_XYZ_Analytics is refilled. The HTML documentation for each schema will output a dependency graph and an optimal refill order for whatever views you have defined.


## Summary
In this tutorial, we have explored grosso modo 80% of the functionality of Tilda when it comes to defining tables and views and generating/managing SQL assets. We looked at:
 * Defining Tables and columns
 * Defining Views and columns
 * Joins
 * Aggregates
 * Pivots
 * Formulas
 * Realization

The whole Tilda json definition is as follows:
```javascript
,{ "name": "Test_XYZ_PivotView"
  ,"description": "A pivoted view of XYZ forms"
  ,"columns":[
      { "sameas": "Form.refnum"  , "name":"formRefnum"     }
     ,{ "sameas": "Form.type"    , "name":"formType"       }
     ,{ "sameas": "Form.fillDate", "name":"formFillDate"   }
     ,{ "sameas": "User.refnum"  , "name":"formUserRefnum" }
     ,{ "sameas": "User.email"   , "name":"formUserEmail"  }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countCorrect"        , "aggregate":"COUNT", "filter":"correct = true"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"countIncorrect"      , "aggregate":"COUNT", "filter":"correct = false"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisTotal", "aggregate":"SUM"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisAvg"  , "aggregate":"AVG"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMin"  , "aggregate":"MIN"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMax"  , "aggregate":"MAX"  }
     ,{ "sameas": "TestAnswer.correct"                             , "aggregate":"MIN", "joinOnly":true  }
    ]
  ,"subWhereX":{
      "clause":["    Form.type = 'XYZ'" 
               ,"and Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Only look at XYZ forms and answers that have not been deleted."
                    ]
    }
  ,"pivots":[
      { "on": "TestAnswer.questionId" 
       ,"aggregates":[
           { "name":"correct"      , "suffix":"_correct"    }
          ,{ "name":"timeMillisMax", "suffix":"_timeMillis" }
         ]
       ,"values":[ { "value":"QX", "description":"Question X" }
                  ,{ "value":"QY", "description":"Question Y" }
                  ,{ "value":"QZ", "description":"Question Z" }
                ]
       ,"interleave":true
      }
    ]
  ,"realize":{
       "primary":{ "columns":["formRefnum"] }
      ,"foreign":[
          { "name":"Form" ,  "srcColumns":["formRefnum"    ], "destObject": "Form" }
         ,{ "name":"User"  , "srcColumns":["formUserRefnum"], "destObject": "User" }
        ]
      ,"indices":[
          { "name":"User", "columns":["formUserRefnum"], "orderBy":["formFillDate desc"] }
         ,{ "name":"Type", "columns":["formType"      ], "orderBy":["formFillDate desc"] }
        ]
    }
 }      



,{ "name": "Test_View"
  ,"description": "A pivoted view of SAT_01 forms"
  ,"columns":[
      { "sameas": "Form.type"    }
     ,{ "sameas": "Form.refnum"  , "name":"testCount"   , "aggregate":"COUNT", "distinct":true }
     ,{ "sameas": "Form.fillDate", "name":"testFirst"   , "aggregate":"MIN"   }
     ,{ "sameas": "Form.fillDate", "name":"testLast"    , "aggregate":"LAST"  }
     ,{ "sameas": "User.refnum"  , "name":"userCount"   , "aggregate":"COUNT", "distinct":true }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCount"          , "aggregate":"COUNT"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCountCorrect"   , "aggregate":"COUNT", "filter":"correct = true"   }
     ,{ "sameas": "TestAnswer.correct"   , "name":"answerCountIncorrect" , "aggregate":"COUNT", "filter":"correct = false"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisTotal", "aggregate":"SUM"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisAvg"  , "aggregate":"AVG"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMin"  , "aggregate":"MIN"  }
     ,{ "sameas": "TestAnswer.timeMillis", "name":"timeMillisMax"  , "aggregate":"MAX"  }
    ]
  ,"subWhereX":{
      "clause":["    Form.deleted is null"
               ,"and TestAnswer.deleted is null"
               ]
     ,"description":["Look at all forms and answers that have not been deleted."
                    ]
    }
  ,"realize":{
       "primary":{ "columns":["type"] }
    }
 }


 
,{ "name": "Test_XYZ_Analytics_View"
  ,"description": "A view of XYZ forms with analytics"
  ,"columns":[
      { "sameas": "Test_XYZ_PivotView.formRefnum"      }
     ,{ "sameas": "Test_XYZ_PivotView.formType"        }
     ,{ "sameas": "Test_XYZ_PivotView.formFillDate"    }
     ,{ "sameas": "Test_XYZ_PivotView.formUserRefnum"  }
     ,{ "sameas": "Test_XYZ_PivotView.formUserEmail"   }
     ,{ "sameas": "Test_XYZ_PivotView.countCorrect"    , "name":"formCountCorrect"    }
     ,{ "sameas": "Test_XYZ_PivotView.timeMillisTotal" , "name":"formTimeMillisTotal" }
     ,{ "sameas": "Test_View.testCount"                }
     ,{ "sameas": "Test_View.answerCountCorrect"       , "name":"testAnswerCountCorrect" }
     ,{ "sameas": "Test_View.timeMillisAvg"            , "name":"testTimeMillisAvg"      }
     
    ]
  ,"joins": [
      { "object": "Test_View"
      , "joinType": "INNER"
      , "on": [ { "db":"*", "clause":"Test_View.\"type\" = Test_XYZ_PivotView.\"formType\"" }
              ]
      }
    ]
 ,"formulaColumns":[
     { "name": "isPassed"
      ,"type": "INTEGER"
      ,"formula":[ 
          "formCountCorrect >= 2"
        ]
      ,"title": "Test Passed"
      ,"description":[
          "Whether the test was passed or not by answering at least 2 out of the 3 questions."
        ]
     }
    ,{ "name": "tookLongerThanAverage"
      ,"type": "INTEGER"
      ,"formula":[ 
          "formTimeMillisTotal > testTimeMillisAvg"
        ]
      ,"title": "Test Took Longer Than Average"
      ,"description":[
          "Whether the test took longer that the average time spent across all tests."
        ]
     }
    ,{ "name": "wasChallenging"
      ,"type": "INTEGER"
      ,"formula":[ 
          "    isPassed=1"
         ,"AND testAnswerCountCorrect < testCount*3/2"
        ]
      ,"title": "Test Was Challenging"
      ,"description":[
          "Whether the test was challenging in that:<LI>"
         ,"  <LI>it was passed,</LI>"
         ,"  <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>"
         ,"</UL>"
        ]
      ,"values":[
           { "value":"0", "description":"The test was not challenging" }
          ,{ "value":"1", "description":"The test was challenging" }
        ]
     }
   ]
 ,"realize":{
       "primary":{ "columns":["formRefnum"] }
      ,"foreign":[
          { "name":"Form" ,  "srcColumns":["formRefnum"    ], "destObject": "Form" }
         ,{ "name":"User"  , "srcColumns":["formUserRefnum"], "destObject": "User" }
        ]
      ,"indices":[
          { "name":"User", "columns":["formUserRefnum"], "orderBy":["formFillDate desc"] }
         ,{ "name":"Type", "columns":["formType"      ], "orderBy":["formFillDate desc"] }
        ]
    }
 }
```

Our three views now generate all the following SQL-level assets:
  - The views Test_XYZ_PivotView, Test_View and Test_XYZ_Analytics_View .
```sql
create or replace view TILDATEST.Test_XYZ_PivotView as 
with T as (
-- 'A pivoted view of XYZ forms'
select TILDATEST.Form."refnum" as "formRefnum" -- The primary key for this record
     , TILDATEST.Form."type" as "formType" -- Form template type
     , trim(TILDATEST.Form."fillDateTZ") as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'fillDate'.
     , TILDATEST.Form."fillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.User."refnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.User."email" as "formUserEmail" -- The user's email
     , TILDATEST.TestAnswer."questionId" as "questionId" -- Question id
     , count(TILDATEST.TestAnswer."correct") filter(where correct = true) as "countCorrect" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = false) as "countIncorrect" -- Whether the answer is correct or not
     , sum(TILDATEST.TestAnswer."timeMillis") as "timeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , avg(TILDATEST.TestAnswer."timeMillis") as "timeMillisAvg" -- Time in milliseconds for the time spent answering the question
     , min(TILDATEST.TestAnswer."timeMillis") as "timeMillisMin" -- Time in milliseconds for the time spent answering the question
     , max(TILDATEST.TestAnswer."timeMillis") as "timeMillisMax" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Form
     inner join TILDATEST.User on TILDATEST.Form."userRefnum" = TILDATEST.User."refnum"
     left  join TILDATEST.TestAnswer on TILDATEST.TestAnswer."formRefnum" = TILDATEST.Form."refnum"
 where (    TILDATEST.Form."type" = 'XYZ'
        and TILDATEST.Form."deleted" is null
        and TILDATEST.TestAnswer."deleted" is null
       )
   and ( TILDATEST.TestAnswer."questionId" in ('QX', 'QY', 'QZ')
       )
 group by 1, 2, 3, 4, 5, 6, 7
) select "formRefnum" 
       , "formType" 
       , "formFillDateTZ" 
       , "formFillDate" 
       , "formUserRefnum" 
       , "formUserEmail" 
     , SUM("countCorrect") as "countCorrect"
     , SUM("countIncorrect") as "countIncorrect"
     , SUM("timeMillisTotal") as "timeMillisTotal"
     , AVG("timeMillisAvg") as "timeMillisAvg"
     , MIN("timeMillisMin") as "timeMillisMin"
     , MAX("timeMillisMax") as "timeMillisMax"
     , MIN("correct") as "correct"
     , MIN("correct") filter (where "questionId"= 'QX')  as "QX_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QX')  as "QX_timeMillis"
     , MIN("correct") filter (where "questionId"= 'QY')  as "QY_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QY')  as "QY_timeMillis"
     , MIN("correct") filter (where "questionId"= 'QZ')  as "QZ_correct"
     , MAX("timeMillisMax") filter (where "questionId"= 'QZ')  as "QZ_timeMillis"
from T
     group by 1, 2, 3, 4, 5, 6
;

COMMENT ON VIEW TILDATEST.Test_XYZ_PivotView IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_XYZ_PivotView as \nwith T as ...';

COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formType" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''fillDate''.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formFillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formUserRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."formUserEmail" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."countCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."countIncorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QX_correct" IS E'Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QX'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QY_correct" IS E'Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QY'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QZ_correct" IS E'Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QZ'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QX_timeMillis" IS E'Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QX'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QY_timeMillis" IS E'Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QY'')';
COMMENT ON COLUMN TILDATEST.Test_XYZ_PivotView."QZ_timeMillis" IS E'Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QZ'')';



create or replace view TILDATEST.Test_View as 
-- 'A pivoted view of SAT_01 forms'
select TILDATEST.Form."type" as "type" -- Form template type
     , count(distinct TILDATEST.Form."refnum") as "testCount" -- The primary key for this record
     , min(TILDATEST.Form."fillDate") as "testFirst" -- The date the form was filled
     , last(TILDATEST.Form."fillDate") as "testLast" -- The date the form was filled
     , count(distinct TILDATEST.User."refnum") as "userCount" -- The primary key for this record
     , count(TILDATEST.TestAnswer."correct") as "answerCount" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = true) as "answerCountCorrect" -- Whether the answer is correct or not
     , count(TILDATEST.TestAnswer."correct") filter(where correct = false) as "answerCountIncorrect" -- Whether the answer is correct or not
     , sum(TILDATEST.TestAnswer."timeMillis") as "timeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , avg(TILDATEST.TestAnswer."timeMillis") as "timeMillisAvg" -- Time in milliseconds for the time spent answering the question
     , min(TILDATEST.TestAnswer."timeMillis") as "timeMillisMin" -- Time in milliseconds for the time spent answering the question
     , max(TILDATEST.TestAnswer."timeMillis") as "timeMillisMax" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Form
     inner join TILDATEST.User on TILDATEST.Form."userRefnum" = TILDATEST.User."refnum"
     left  join TILDATEST.TestAnswer on TILDATEST.TestAnswer."formRefnum" = TILDATEST.Form."refnum"
 where (    TILDATEST.Form."deleted" is null
        and TILDATEST.TestAnswer."deleted" is null
       )
     group by 1
;

COMMENT ON VIEW TILDATEST.Test_View IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_View as ...';

COMMENT ON COLUMN TILDATEST.Test_View."type" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_View."testCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."testFirst" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."testLast" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."userCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."answerCount" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountIncorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMax" IS E'Time in milliseconds for the time spent answering the question';



create or replace view TILDATEST.Test_XYZ_Analytics_View as 
select /*DoFormulasSuperView*/
"formRefnum" -- COLUMN
     , "formType" -- COLUMN
     , "formFillDateTZ" -- COLUMN
     , "formFillDate" -- COLUMN
     , "formUserRefnum" -- COLUMN
     , "formUserEmail" -- COLUMN
     , "formCountCorrect" -- COLUMN
     , "formTimeMillisTotal" -- COLUMN
     , "testCount" -- COLUMN
     , "testAnswerCountCorrect" -- COLUMN
     , "testTimeMillisAvg" -- COLUMN
     -- Whether the test was passed or not by answering at least 2 out of the 3 questions.
     , (coalesce("formCountCorrect", 0) >= 2)::integer as "isPassed"
     -- Whether the test took longer that the average time spent across all tests.
     , (coalesce("formTimeMillisTotal", 0) > coalesce("testTimeMillisAvg", 0))::integer as "tookLongerThanAverage"
     -- Whether the test was challenging in that:<LI>
     --   <LI>it was passed,</LI>
     --   <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>
     -- </UL>
     , ((coalesce("formCountCorrect", 0) >= 2)::integer=1 AND coalesce("testAnswerCountCorrect", 0) < coalesce("testCount", 0)*3/2)::integer as "wasChallenging"

 from (
-- 'A view of XYZ forms with analytics'
select TILDATEST.Test_XYZ_PivotView."formRefnum" as "formRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_PivotView."formType" as "formType" -- Form template type
     , TILDATEST.Test_XYZ_PivotView."formFillDateTZ" as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'formFillDate'.
     , TILDATEST.Test_XYZ_PivotView."formFillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.Test_XYZ_PivotView."formUserRefnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_PivotView."formUserEmail" as "formUserEmail" -- The user's email
     , TILDATEST.Test_XYZ_PivotView."countCorrect" as "formCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_XYZ_PivotView."timeMillisTotal" as "formTimeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , TILDATEST.Test_View."testCount" as "testCount" -- The primary key for this record
     , TILDATEST.Test_View."answerCountCorrect" as "testAnswerCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_View."timeMillisAvg" as "testTimeMillisAvg" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Test_XYZ_PivotView
     inner join TILDATEST.Test_View on Test_View."type" = Test_XYZ_PivotView."formType"

      ) as T
;

COMMENT ON VIEW TILDATEST.Test_XYZ_Analytics_View IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_XYZ_Analytics_View as ...';

COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formType" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''formFillDate''.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formFillDate" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formUserRefnum" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formUserEmail" IS E'The user''s email';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."formTimeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testAnswerCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."testTimeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."isPassed" IS E'The calculated formula: Whether the test was passed or not by answering at least 2 out of the 3 questions.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."tookLongerThanAverage" IS E'The calculated formula: Whether the test took longer that the average time spent across all tests.';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_View."wasChallenging" IS E'The calculated formula: Whether the test was challenging in that:<LI>\n  <LI>it was passed,</LI>\n  <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>\n</UL>';
```

  - Realized tables Test_XYZ_Realized, Test_Realized, Test_XYZ_Analytics_Realized
```sql
create table if not exists TILDATEST.Test_XYZ_Realized -- Realized table for view TILDATEST.Test_XYZ_PivotView: A pivoted view of XYZ forms
 (  "formRefnum"       bigint            not null   -- The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formRefnum)
  , "formType"         varchar(40)                  -- Form template type (from TILDATEST.Test_XYZ_PivotView.formType)
  , "formFillDateTZ"   varchar(10)                  -- Generated helper column to hold the time zone ID for 'formFillDate'. (from TILDATEST.Test_XYZ_PivotView.formFillDateTZ)
  , "formFillDate"     timestamptz                  -- The date the form was filled (from TILDATEST.Test_XYZ_PivotView.formFillDate)
  , "formUserRefnum"   bigint                       -- The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formUserRefnum)
  , "formUserEmail"    varchar(255)                 -- The user's email (from TILDATEST.Test_XYZ_PivotView.formUserEmail)
  , "countCorrect"     bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countCorrect)
  , "countIncorrect"   bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countIncorrect)
  , "timeMillisTotal"  bigint                       -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisTotal)
  , "timeMillisAvg"    double precision             -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisAvg)
  , "timeMillisMin"    integer                      -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisMin)
  , "QX_correct"       boolean                      -- Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QX') (from TILDATEST.Test_XYZ_PivotView.QX_correct)
  , "QX_timeMillis"    integer                      -- Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QX') (from TILDATEST.Test_XYZ_PivotView.QX_timeMillis)
  , "QY_correct"       boolean                      -- Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QY') (from TILDATEST.Test_XYZ_PivotView.QY_correct)
  , "QY_timeMillis"    integer                      -- Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QY') (from TILDATEST.Test_XYZ_PivotView.QY_timeMillis)
  , "QZ_correct"       boolean                      -- Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId='QZ') (from TILDATEST.Test_XYZ_PivotView.QZ_correct)
  , "QZ_timeMillis"    integer                      -- Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId='QZ') (from TILDATEST.Test_XYZ_PivotView.QZ_timeMillis)
  , PRIMARY KEY("formRefnum")
  , CONSTRAINT fk_Test_XYZ_Realized_Form FOREIGN KEY ("formRefnum") REFERENCES TILDATEST.Form ON DELETE restrict ON UPDATE cascade
  , CONSTRAINT fk_Test_XYZ_Realized_User FOREIGN KEY ("formUserRefnum") REFERENCES TILDATEST.User ON DELETE restrict ON UPDATE cascade
 );
COMMENT ON TABLE TILDATEST.Test_XYZ_Realized IS E'Realized table for view TILDATEST.Test_XYZ_PivotView: A pivoted view of XYZ forms';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formType" IS E'Form template type (from TILDATEST.Test_XYZ_PivotView.formType)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''formFillDate''. (from TILDATEST.Test_XYZ_PivotView.formFillDateTZ)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formFillDate" IS E'The date the form was filled (from TILDATEST.Test_XYZ_PivotView.formFillDate)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formUserRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_PivotView.formUserRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."formUserEmail" IS E'The user''s email (from TILDATEST.Test_XYZ_PivotView.formUserEmail)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."countCorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countCorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."countIncorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_PivotView.countIncorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisTotal)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisAvg)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_PivotView.timeMillisMin)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QX_correct" IS E'Question X (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QX'') (from TILDATEST.Test_XYZ_PivotView.QX_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QX_timeMillis" IS E'Question X (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QX'') (from TILDATEST.Test_XYZ_PivotView.QX_timeMillis)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QY_correct" IS E'Question Y (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QY'') (from TILDATEST.Test_XYZ_PivotView.QY_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QY_timeMillis" IS E'Question Y (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QY'') (from TILDATEST.Test_XYZ_PivotView.QY_timeMillis)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QZ_correct" IS E'Question Z (pivot of MIN(TILDATEST.TestAnswer.correct) on TILDATEST.TestAnswer.questionId=''QZ'') (from TILDATEST.Test_XYZ_PivotView.QZ_correct)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Realized."QZ_timeMillis" IS E'Question Z (pivot of MAX(TILDATEST.TestAnswer.timeMillis) on TILDATEST.TestAnswer.questionId=''QZ'') (from TILDATEST.Test_XYZ_PivotView.QZ_timeMillis)';
CREATE INDEX IF NOT EXISTS Test_XYZ_Realized_User ON TILDATEST.Test_XYZ_Realized ("formUserRefnum", "formFillDate" DESC);
CREATE INDEX IF NOT EXISTS Test_XYZ_Realized_Type ON TILDATEST.Test_XYZ_Realized ("formType", "formFillDate" DESC);

COMMENT ON VIEW TILDATEST.Test_View IS E'-- DDL META DATA VERSION 2019-01-09\ncreate or replace view TILDATEST.Test_View as ...';

COMMENT ON COLUMN TILDATEST.Test_View."type" IS E'Form template type';
COMMENT ON COLUMN TILDATEST.Test_View."testCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."testFirst" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."testLast" IS E'The date the form was filled';
COMMENT ON COLUMN TILDATEST.Test_View."userCount" IS E'The primary key for this record';
COMMENT ON COLUMN TILDATEST.Test_View."answerCount" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountCorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."answerCountIncorrect" IS E'Whether the answer is correct or not';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question';
COMMENT ON COLUMN TILDATEST.Test_View."timeMillisMax" IS E'Time in milliseconds for the time spent answering the question';



create table if not exists TILDATEST.Test_Realized -- Realized table for view TILDATEST.Test_View: A pivoted view of SAT_01 forms
 (  "type"                  varchar(40)       not null   -- Form template type (from TILDATEST.Test_View.type)
  , "testCount"             bigint                       -- The primary key for this record (from TILDATEST.Test_View.testCount)
  , "testFirst"             timestamptz                  -- The date the form was filled (from TILDATEST.Test_View.testFirst)
  , "testLast"              timestamptz                  -- The date the form was filled (from TILDATEST.Test_View.testLast)
  , "userCount"             bigint                       -- The primary key for this record (from TILDATEST.Test_View.userCount)
  , "answerCount"           bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_View.answerCount)
  , "answerCountCorrect"    bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_View.answerCountCorrect)
  , "answerCountIncorrect"  bigint                       -- Whether the answer is correct or not (from TILDATEST.Test_View.answerCountIncorrect)
  , "timeMillisTotal"       bigint                       -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisTotal)
  , "timeMillisAvg"         double precision             -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisAvg)
  , "timeMillisMin"         integer                      -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisMin)
  , "timeMillisMax"         integer                      -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisMax)
  , PRIMARY KEY("type")
 );
COMMENT ON TABLE TILDATEST.Test_Realized IS E'Realized table for view TILDATEST.Test_View: A pivoted view of SAT_01 forms';
COMMENT ON COLUMN TILDATEST.Test_Realized."type" IS E'Form template type (from TILDATEST.Test_View.type)';
COMMENT ON COLUMN TILDATEST.Test_Realized."testCount" IS E'The primary key for this record (from TILDATEST.Test_View.testCount)';
COMMENT ON COLUMN TILDATEST.Test_Realized."testFirst" IS E'The date the form was filled (from TILDATEST.Test_View.testFirst)';
COMMENT ON COLUMN TILDATEST.Test_Realized."testLast" IS E'The date the form was filled (from TILDATEST.Test_View.testLast)';
COMMENT ON COLUMN TILDATEST.Test_Realized."userCount" IS E'The primary key for this record (from TILDATEST.Test_View.userCount)';
COMMENT ON COLUMN TILDATEST.Test_Realized."answerCount" IS E'Whether the answer is correct or not (from TILDATEST.Test_View.answerCount)';
COMMENT ON COLUMN TILDATEST.Test_Realized."answerCountCorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_View.answerCountCorrect)';
COMMENT ON COLUMN TILDATEST.Test_Realized."answerCountIncorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_View.answerCountIncorrect)';
COMMENT ON COLUMN TILDATEST.Test_Realized."timeMillisTotal" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisTotal)';
COMMENT ON COLUMN TILDATEST.Test_Realized."timeMillisAvg" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisAvg)';
COMMENT ON COLUMN TILDATEST.Test_Realized."timeMillisMin" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisMin)';
COMMENT ON COLUMN TILDATEST.Test_Realized."timeMillisMax" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_View.timeMillisMax)';



create table if not exists TILDATEST.Test_XYZ_Analytics_Realized -- Realized table for view TILDATEST.Test_XYZ_Analytics_View: A view of XYZ forms with analytics
 (  "formRefnum"              bigint            not null   -- The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.formRefnum)
  , "formType"                varchar(40)                  -- Form template type (from TILDATEST.Test_XYZ_Analytics_View.formType)
  , "formFillDateTZ"          varchar(10)                  -- Generated helper column to hold the time zone ID for 'formFillDate'. (from TILDATEST.Test_XYZ_Analytics_View.formFillDateTZ)
  , "formFillDate"            timestamptz                  -- The date the form was filled (from TILDATEST.Test_XYZ_Analytics_View.formFillDate)
  , "formUserRefnum"          bigint                       -- The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.formUserRefnum)
  , "formUserEmail"           varchar(255)                 -- The user's email (from TILDATEST.Test_XYZ_Analytics_View.formUserEmail)
  , "formCountCorrect"        boolean                      -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_Analytics_View.formCountCorrect)
  , "formTimeMillisTotal"     bigint                       -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_Analytics_View.formTimeMillisTotal)
  , "testCount"               bigint                       -- The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.testCount)
  , "testAnswerCountCorrect"  boolean                      -- Whether the answer is correct or not (from TILDATEST.Test_XYZ_Analytics_View.testAnswerCountCorrect)
  , "testTimeMillisAvg"       double precision             -- Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_Analytics_View.testTimeMillisAvg)
  , "isPassed"                integer                      -- Formula column '<B>Test Passed</B>' (from TILDATEST.Test_XYZ_Analytics_View.isPassed)
  , "tookLongerThanAverage"   integer                      -- Formula column '<B>Test Took Longer Than Average</B>' (from TILDATEST.Test_XYZ_Analytics_View.tookLongerThanAverage)
  , "wasChallenging"          integer                      -- Formula column '<B>Test Was Challenging</B>' (from TILDATEST.Test_XYZ_Analytics_View.wasChallenging)
  , PRIMARY KEY("formRefnum")
  , CONSTRAINT fk_Test_XYZ_Analytics_Realized_Form FOREIGN KEY ("formRefnum") REFERENCES TILDATEST.Form ON DELETE restrict ON UPDATE cascade
  , CONSTRAINT fk_Test_XYZ_Analytics_Realized_User FOREIGN KEY ("formUserRefnum") REFERENCES TILDATEST.User ON DELETE restrict ON UPDATE cascade
 );
COMMENT ON TABLE TILDATEST.Test_XYZ_Analytics_Realized IS E'Realized table for view TILDATEST.Test_XYZ_Analytics_View: A view of XYZ forms with analytics';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.formRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formType" IS E'Form template type (from TILDATEST.Test_XYZ_Analytics_View.formType)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formFillDateTZ" IS E'Generated helper column to hold the time zone ID for ''formFillDate''. (from TILDATEST.Test_XYZ_Analytics_View.formFillDateTZ)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formFillDate" IS E'The date the form was filled (from TILDATEST.Test_XYZ_Analytics_View.formFillDate)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formUserRefnum" IS E'The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.formUserRefnum)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formUserEmail" IS E'The user''s email (from TILDATEST.Test_XYZ_Analytics_View.formUserEmail)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formCountCorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_Analytics_View.formCountCorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."formTimeMillisTotal" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_Analytics_View.formTimeMillisTotal)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."testCount" IS E'The primary key for this record (from TILDATEST.Test_XYZ_Analytics_View.testCount)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."testAnswerCountCorrect" IS E'Whether the answer is correct or not (from TILDATEST.Test_XYZ_Analytics_View.testAnswerCountCorrect)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."testTimeMillisAvg" IS E'Time in milliseconds for the time spent answering the question (from TILDATEST.Test_XYZ_Analytics_View.testTimeMillisAvg)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."isPassed" IS E'Formula column ''<B>Test Passed</B>'' (from TILDATEST.Test_XYZ_Analytics_View.isPassed)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."tookLongerThanAverage" IS E'Formula column ''<B>Test Took Longer Than Average</B>'' (from TILDATEST.Test_XYZ_Analytics_View.tookLongerThanAverage)';
COMMENT ON COLUMN TILDATEST.Test_XYZ_Analytics_Realized."wasChallenging" IS E'Formula column ''<B>Test Was Challenging</B>'' (from TILDATEST.Test_XYZ_Analytics_View.wasChallenging)';
CREATE INDEX IF NOT EXISTS Test_XYZ_Analytics_Realized_User ON TILDATEST.Test_XYZ_Analytics_Realized ("formUserRefnum", "formFillDate" DESC);
CREATE INDEX IF NOT EXISTS Test_XYZ_Analytics_Realized_Type ON TILDATEST.Test_XYZ_Analytics_Realized ("formType", "formFillDate" DESC);
```

  - Refill functions Refill_Test_XYZ_Realized(), Refill_Test_Realized() and Refill_Test_XYZ_Analytics_Realized()
```sql
DROP FUNCTION IF EXISTS TILDATEST.Refill_Test_XYZ_Realized();
CREATE OR REPLACE FUNCTION TILDATEST.Refill_Test_XYZ_Realized()
 RETURNS boolean AS $$
BEGIN
  TRUNCATE TILDATEST.Test_XYZ_Realized;
  INSERT INTO TILDATEST.Test_XYZ_Realized ("formRefnum", "formType", "formFillDateTZ", "formFillDate", "formUserRefnum", "formUserEmail", "countCorrect", "countIncorrect", "timeMillisTotal", "timeMillisAvg", "timeMillisMin", "QX_correct", "QX_timeMillis", "QY_correct", "QY_timeMillis", "QZ_correct", "QZ_timeMillis")
     SELECT /*genRealizedColumnList*/"formRefnum" -- COLUMN
          ,"formType" -- COLUMN
          ,"formFillDateTZ" -- COLUMN
          ,"formFillDate" -- COLUMN
          ,"formUserRefnum" -- COLUMN
          ,"formUserEmail" -- COLUMN
          ,"countCorrect" -- COLUMN
          ,"countIncorrect" -- COLUMN
          ,"timeMillisTotal" -- COLUMN
          ,"timeMillisAvg" -- COLUMN
          ,"timeMillisMin" -- COLUMN
          , "QX_correct" -- PIVOT COLUMN
          , "QX_timeMillis" -- PIVOT COLUMN
          , "QY_correct" -- PIVOT COLUMN
          , "QY_timeMillis" -- PIVOT COLUMN
          , "QZ_correct" -- PIVOT COLUMN
          , "QZ_timeMillis" -- PIVOT COLUMN
     FROM TILDATEST.Test_XYZ_PivotView;
  ANALYZE TILDATEST.Test_XYZ_Realized;
  return true;
END; $$
LANGUAGE PLPGSQL;



DROP FUNCTION IF EXISTS TILDATEST.Refill_Test_Realized();
CREATE OR REPLACE FUNCTION TILDATEST.Refill_Test_Realized()
 RETURNS boolean AS $$
BEGIN
  TRUNCATE TILDATEST.Test_Realized;
  INSERT INTO TILDATEST.Test_Realized ("type", "testCount", "testFirst", "testLast", "userCount", "answerCount", "answerCountCorrect", "answerCountIncorrect", "timeMillisTotal", "timeMillisAvg", "timeMillisMin", "timeMillisMax")
     SELECT /*genRealizedColumnList*/"type" -- COLUMN
          ,"testCount" -- COLUMN
          ,"testFirst" -- COLUMN
          ,"testLast" -- COLUMN
          ,"userCount" -- COLUMN
          ,"answerCount" -- COLUMN
          ,"answerCountCorrect" -- COLUMN
          ,"answerCountIncorrect" -- COLUMN
          ,"timeMillisTotal" -- COLUMN
          ,"timeMillisAvg" -- COLUMN
          ,"timeMillisMin" -- COLUMN
          ,"timeMillisMax" -- COLUMN
     FROM TILDATEST.Test_View;
  ANALYZE TILDATEST.Test_Realized;
  return true;
END; $$
LANGUAGE PLPGSQL;



DROP FUNCTION IF EXISTS TILDATEST.Refill_Test_XYZ_Analytics_Realized();
CREATE OR REPLACE FUNCTION TILDATEST.Refill_Test_XYZ_Analytics_Realized()
 RETURNS boolean AS $$
BEGIN
  TRUNCATE TILDATEST.Test_XYZ_Analytics_Realized;
  INSERT INTO TILDATEST.Test_XYZ_Analytics_Realized ("formRefnum", "formType", "formFillDateTZ", "formFillDate", "formUserRefnum", "formUserEmail", "formCountCorrect", "formTimeMillisTotal", "testCount", "testAnswerCountCorrect", "testTimeMillisAvg", "isPassed", "tookLongerThanAverage", "wasChallenging")
     SELECT /*genRealizedColumnList*/"formRefnum" -- COLUMN
          ,"formType" -- COLUMN
          ,"formFillDateTZ" -- COLUMN
          ,"formFillDate" -- COLUMN
          ,"formUserRefnum" -- COLUMN
          ,"formUserEmail" -- COLUMN
          ,"formCountCorrect" -- COLUMN
          ,"formTimeMillisTotal" -- COLUMN
          ,"testCount" -- COLUMN
          ,"testAnswerCountCorrect" -- COLUMN
          ,"testTimeMillisAvg" -- COLUMN
          ,"isPassed" -- FORMULA
          ,"tookLongerThanAverage" -- FORMULA
          ,"wasChallenging" -- FORMULA
     FROM TILDATMP.TILDATEST_Test_XYZ_Analytics_View_R;
  ANALYZE TILDATEST.Test_XYZ_Analytics_Realized;
  return true;
END; $$
LANGUAGE PLPGSQL;
```

  - _R realized-based parallel view TILDATMP.TILDATEST_Test_XYZ_Analytics_View_R 
```sql
create or replace view TILDATMP.TILDATEST_Test_XYZ_Analytics_View_R as 
select /*DoFormulasSuperView*/
"formRefnum" -- COLUMN
     , "formType" -- COLUMN
     , "formFillDateTZ" -- COLUMN
     , "formFillDate" -- COLUMN
     , "formUserRefnum" -- COLUMN
     , "formUserEmail" -- COLUMN
     , "formCountCorrect" -- COLUMN
     , "formTimeMillisTotal" -- COLUMN
     , "testCount" -- COLUMN
     , "testAnswerCountCorrect" -- COLUMN
     , "testTimeMillisAvg" -- COLUMN
     -- Whether the test was passed or not by answering at least 2 out of the 3 questions.
     , (coalesce("formCountCorrect", 0) >= 2)::integer as "isPassed"
     -- Whether the test took longer that the average time spent across all tests.
     , (coalesce("formTimeMillisTotal", 0) > coalesce("testTimeMillisAvg", 0))::integer as "tookLongerThanAverage"
     -- Whether the test was challenging in that:<LI>
     --   <LI>it was passed,</LI>
     --   <LI>and overall, less than a third of answers across all tests were answered correctly.</LI>
     -- </UL>
     , ((coalesce("formCountCorrect", 0) >= 2)::integer=1 AND coalesce("testAnswerCountCorrect", 0) < coalesce("testCount", 0)*3/2)::integer as "wasChallenging"

 from (
-- 'A view of XYZ forms with analytics'
select TILDATEST.Test_XYZ_Realized."formRefnum" as "formRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_Realized."formType" as "formType" -- Form template type
     , TILDATEST.Test_XYZ_Realized."formFillDateTZ" as "formFillDateTZ" -- Generated helper column to hold the time zone ID for 'formFillDate'.
     , TILDATEST.Test_XYZ_Realized."formFillDate" as "formFillDate" -- The date the form was filled
     , TILDATEST.Test_XYZ_Realized."formUserRefnum" as "formUserRefnum" -- The primary key for this record
     , TILDATEST.Test_XYZ_Realized."formUserEmail" as "formUserEmail" -- The user's email
     , TILDATEST.Test_XYZ_Realized."countCorrect" as "formCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_XYZ_Realized."timeMillisTotal" as "formTimeMillisTotal" -- Time in milliseconds for the time spent answering the question
     , TILDATEST.Test_Realized."testCount" as "testCount" -- The primary key for this record
     , TILDATEST.Test_Realized."answerCountCorrect" as "testAnswerCountCorrect" -- Whether the answer is correct or not
     , TILDATEST.Test_Realized."timeMillisAvg" as "testTimeMillisAvg" -- Time in milliseconds for the time spent answering the question
  from TILDATEST.Test_XYZ_Realized
     inner join TILDATEST.Test_Realized on Test_Realized."type" = Test_XYZ_Realized."formType"

      ) as T
;
```

This is a non-trivial example with complex pivoting views and interesting analytical measures and performance-oriented constructs. The Tilda JSON definition is 150 lines long and just the SQL assets generated represent 500 lines of SQL you wouldn't want to be managing yourself directly.

## ... And One More Thing
You may have noticed that we sprinkled a lot of descriptions across all our definitions. Documentation is mandatory in Tilda. If this bothers you, just type "Blah..." for dummy fillers. But this is what you'd miss: 
 > TILDA___Docs.TILDATEST.html

This is VERY significant:
 * Documentation is automatically generated
 * Documentation has a dynamic search feature
 * Dependency semantics are fully understood by Tilda, so dependencies when creating a view, dependencies when creating formulas, dependencies when creating pivots are all managed and surfaced as links throughout the page. From a given view column, you can trace the entire lineage back to the source table column(s) for example.
 * You can attach attractive simplified ER diagrams to the docs maintained through the Tilda Chrome Extension Tool.
 * For formulas in particular, the combination if readable SQL fragments and detailed documentation ensures that your code and docs don't get out of sync easily, a real nasty issue in any complex data-oriented project.
 * Documentation is delivered in the form of self-contained HTML files that are easy to host, distribute as attachments in emails etc...

## Further Readings
 - We did not delve into the details of the meta-data kept about formulas declared as measures.
 - We did not discuss the Tilda.KEY table and how primary keys are automatically generated.
 - We did not look at all at the migration process and the iterative aproach to data work it encourages.
 - We did not discuss how the structure of the Tilda JSON definition makes managing model assets easy via versioning (in Git for exmaple) compared to other tools where generated assets are not clean.
 - We did not look at any of the Java code generated and the programming model to access Data through Tilda.
 - We did not look at how Java compiler-driven assists help iterate and refactor models dramatically while keeping a handle on your application code.
