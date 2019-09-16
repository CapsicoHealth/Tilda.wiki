|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 9\| First Tutorial Part 9: Shadow Realized Views]] | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 11 -->\| First Tutorial Part 11: One More Thing...]]|


# Wrap Up

In this tutorial, we have explored grosso modo 80% of the functionality of Tilda when it comes to defining tables and views and generating/managing SQL assets. We looked at:
 * Defining Tables And Columns
 * Defining Views And Columns
 * Joins
 * Aggregates
 * Pivots
 * Formulas
 * Realization And Refills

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

In this tutorial, we covered a non-trivial example with complex pivoting views, interesting analytical measures and performance-oriented constructs. The Tilda JSON definition is 150 lines long and just the SQL assets generated represent 500 lines of SQL you wouldn't want to be managing yourself directly.

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 9\| First Tutorial Part 9: Shadow Realized Views]] | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 11 -->\| First Tutorial Part 11: One More Thing...]]|
