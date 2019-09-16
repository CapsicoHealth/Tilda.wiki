<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Realization and Refills
One issue with any complex view is that they tend to be slow if you are dealing with more complex joins and millions of records. So how do we deal with this? View materialization is an answer most databases have implemented. Materializing a view is akin to copying all the data into a table. Fully denormalized, and without any joins, accessing that table becomes MUCH faster in MOST cases. At a high level, it's functionally equivalent to doing
```sql
create table X as select * from X_view
```

Databases provide some automation and maintenance capabilities so that view materialization is often better than the quick and dirty SQL above. However, it might not always be the best answer:
 * A view may be rather complex and refreshing the materialized table under the covers may not be trivial, sometimes requiring the entire view to be recomputed.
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

The process of realizing a view is called a "refill". Declaring realization is simple:

```javascript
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

The fields are:
 * **name**: An optional name for the target table. If not provided, the name of the view will be used where the "View" or "PivotView" suffixes will be replaced by "Realized".
 * **primary**: Defines a primary key, if applicable. 
 * **foreign**: Defines one or more foreign keys, if applicable. 
 * **indices**: Defines one or more indices, if applicable. 
 * **upsert**: Define the columns used for tracking the last time data was touched or deleted in order to support incremental realization.
    * **upsertTS**: One or more timestamp columns (LEAST will be used) that would indicate data has been updated.
    * **deleteTS**: A timestamp columns that would indicate data has been marked for deletion.

:balloon: **NOTE**: There were a lot of heated conversations around whether the realized table should be allowed a custom name. On the one hand, enforcing "Realized" on the target table name proved to be a good thing as people looking at the schema know exactly how they work and could look up their corresponding view without having to look at docs. On the other hand, we faced a few scenarios where the target table was intended for users outside of our group who dictated the names of the tables they wanted to look at. One way would have been to simple create a .* view over the realized table, but that seemed like a weird thing to do (i.e., a view generates a table which we then re-wrap into a view). In the end, too many customers of the data we were preparing requested that feature.

:balloon: **NOTE**: The "upsert" feature is still being worked on with no ETA as of Sept 2019. The information above is therefore tentative and will be updated when the feature lands. In the meantime, Realization processes, i.e. Refills, go over the entire data from the View and is therefore not incremental.
  * **THIS IS RECOGNIZED AS AN ISSUE AND A KEY FEATURE TO MAKE REALIZATION TRULY SCALABLE**.
  * In the project mentioned above, we pivotted 590 columns over 500K assessments and 140M question/answers for the [[OASIS|https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/HomeHealthQualityInits/Downloads/draft-OASIS-D-Guidance-Manual-7-2-2018.pdf]] spec.
    * That pivotting view took about 15mn to realize nightly on a system with 32GB memory, 16 cores and SSDs.
    * Postgres is also quite efficient with views so we are able to realize multiple pivot tables concurrently: The HIS, OASIS, ICC and Physical Assessment example mentioned above above concurrently take under 20mn altogether, which was very acceptable for this project where the ETL is run nightly.
    * A prototype implementation of the upsert version of realization takes < 1mn assuming about 2.5K assessments are created every day, 7.5K are modified, and low 100's are deleted.

The realization will create and maintain 2 assets:
- A definition for a new table to host the contents of the view realization.
- A database function to do the "refill" (i.e., realize the view).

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
