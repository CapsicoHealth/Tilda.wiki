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
 - The target table exists implicitly in the Tilda model which makes further views or other constructs possible on top of a performing version of the data.
 - The process of realizing a view is called a "refill".

## Realization declaration

Declaring realization is simple:

```json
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

:balloon: **NOTE**: There were a lot of heated conversations around whether the realized table should be allowed a custom name. On the one hand, enforcing the suffix "Realized" on the target table name proved to be a good thing as people looking at the schema know exactly how they work and could look up their corresponding view without having to look at docs. On the other hand, we faced cases where the target table was intended for groups who needed to dictate the names of the tables they wanted to look at. As a result, we added two new attributes where you can explicitly name the output table and optionally the target schema (useful to co-locate a number of realized tables often used as flattened data-marts in one schema destination):

```json
  ,"realize":{
       "name":"MyRealizedTableX"
      ,"targetSchema":"MySchema"
      ,"primary":{ "columns":["formRefnum"] }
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

## Incremental Realization (V2)
With V2, we added incremental support. The syntax is as follows:
```json
  ,"realize":{
       ...
      ,"incremental":{
          "deleteFirst": true
         ,"whereClause": "vgLastUpdated >= ${START_DATE} - 30 or vgStatus='CURRENT'"
        }
    }
```

This is a tricky feature that needs to be used with care and properly tested as many parameters become important to consider when dealing with incremental logic. Critical to the proper functioning of such logic first is to have proper record-keeping timestamps in your tables. Thankfully, Tilda by design automatically adds three "life-cycle" timestamps by default unless otherwise blocked. These columns are "created", "lastUpdated" and "deleted". Let's examine the various scenarios that you need to think about.

### Where-Clause design
Designing the right where-clause for your incremental logic is not necessarily obvious. You must capture the notion of "updated" but that can often go beyond the "lastUpdated" flag of the main table. You may have a very complex view with many dependencies. Understanding those dependencies is the Key. For example, imagine that you are rolling up aggregate results for tests at the student level and your view uses data from both tables. A final "realized" record will therefore need updating if either of the records used under the covers get updated. Imagine a simple Student table and a Test table. Your where-clause would have to look at the both sets of "lastUpdated", i.e., "GREATEST(Student.lastUpdated, Test.lastUpdated)". 

### Record deletion
If you have data that can be deleted (physically or simply with the "deleted" timestamp marker), it's possible and even likely that a record gets deleted between two realization calls. In this case, logic in your view might miss such records based on how you specified your where-clause and joins. In that case, it's important to sweep first and delete records before doing an incremental realization.

Let's assume a system where we keep student tests and for some reason, some tests can be canceled or deleted. If you create a complex view assembling various metrics about a test, it would make sense to not keep them around if that test was no longer considered valid.
- The view explicitly excludes those records ("deleted" is null in the where clause)
- On Monday, a test was added
- On Monday night, the realization process occurred and the record for that test was written to the realized table.
- On Tuesday, that test was deleted (marked as deleted) and more tests were added
- On Tuesday night, the realization process runs and doesn't see the deleted record.

There is no other choice but to delete the records "touched" between Monday night and Tuesday night and refill the data, which will omit the recently deleted record. The attribute "deleteFirst" does exactly that, using the "whereClause" supplied against the realized table instead of the source view.







## Index Templates(V2)
```json
  ,"realize":{
      ...
      ,"indexTemplates":[
          { "name":"i", "columns":["test*"], "orderBy":["formUserRefnum"], "subWhere":"?=1" }
        ]

    }
```
