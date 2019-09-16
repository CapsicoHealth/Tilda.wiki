# Some Test-Level Analytics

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
  * The COUNT on "correct" to count the total number of answers may seem counter intuitive, but COUNT(someCol) is the same as count(*) if that column has no null values. We could as easily have done a COUNT on FormAnswer.refnum which would have been more intuitive, but not serve as a good example for a common trick.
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
 - What are the most and least popular tests in terms of the number of times they were taken?
 - Who are the users who took the most tests?
 - Who are the users who took tests more than once?
 - Which tests are taken most often by the same users?

If you can aggregate it and/or pivot it, you can find all of that out.

:balloon: **NOTE**: By the way, that extra Tilda JSON markup for TestAnswer, Test_XYZ_PivotView and Test_View added an extra 80 lines. That generated an extra 130 lines of SQL and comments. Of course, we are focusing on the SQL/Schema management aspects of Tilda and under the covers, many more assets such as Java, JavaScript and documentation is generated as we'll see in a follow up tutorial.

:balloon: **NOTE**: You may think that 80 Vs 130 is not such a big deal, but at scale it counts. More complex models add even more advantages in terms of maintainability. Most importantly, you have a living breathing model, and as you iterate through your development work, adding new columns, new pivots, new aggregates becomes trivial, and Tilda handles everything else, including automated migration and documentation. Migration in particular can be nasty with views since managing dependencies can become quite complex and creating migration scripts impractical at scale.
