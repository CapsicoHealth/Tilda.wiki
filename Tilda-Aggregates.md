
<-- [[View Columns|Tilda JSON Syntax: View Columns]]

When defining a view, one of the most powerful, and most often used, concept is that of aggregates. This is especially important for analytical workloads. The simplest example is to think about an Orders table containing customer orders. A typical design is to have a date, a total amount and a customer id for example. In practice, there would be of course additional fields such as the store where the purchase occurred, and a way to list the individual items purchased. But for the purpose of this example, let's just simplify to loOk at a main orders table. A common task is to simply get the total sales per month.
```sql
select date_trunc('month', dt)::DATE, sum(amt) 
  from Orders
 where dt >= date_trunc('year', dt)::DATE 
 group by 1 
 order by 1
```

With Tilda views, you can define aggregates in simple and powerful ways:
```js
// An aggregate view column
{ "sameAs":"someSchema.SomeTable.someColumnInt" 
 ,"name": "someColumnIntX"
 ,"description":"ColumnInt X blah blah blah"
 ,"aggregate": "SUM"|"AVG"|"MIN"|"FIRST"|"MAX"|"LAST"
              |"DEV"|"VAR"|"COUNT"|"ARRAY"|"ARRAYCAT"
              |"ROW_NUMBER"|"RANK"|"PERCENT_RANK"
              |"LEAD"|"LAG"|"NTH_VALUE"
 ,"orderBy":["col1","col2"]
 ,"partitionBy":["col3","col4"]
 ,"range": "((UNBOUNDED|\\d+|CURRENT)\\s+(PRECEDING|FOLLOWING|ROW))\\s+AND\\s+((UNBOUNDED|\\d+|CURRENT)\\s+(PRECEDING|FOLLOWING|ROW))"
 ,"distinct": true|false
 ,"filter": "\"colA\" > 10"
}
```

The first thing to understand is that in Tilda, window and aggregate functions have been unified syntatically. The way "lag" or "max" are defined is the same, but semantically, they are quite different. Postgres has a nice write-up here [https://www.postgresql.org/docs/current/tutorial-window.html](https://www.postgresql.org/docs/current/tutorial-window.html). In very simplistic ways, aggregates group multiple rows together as one final row, whereas window functions take values from multiple rows but flattens those values for every original row.

With Tilda, the differentiator between the two is expressed withthe following conventions:
* The functions SUM, AVG, MIN, FIRST, MAX, LAST, DEV, VAR, COUNT, ARRAY and ARRAYCAT are by default normal aggregates.
* The functions ROW_NUMBER, RANK, PERCENT_RANK, LEAD, LAG and NTH_VALUE are always window functions and will require "partitionBy" to be specified, and optionally, "range".
* If you specify the "partitionBy" attribute, the function used will always be so as a window function.
* If you specify the "partitionBy" attribute, the "range" attribute is optional and obviously, you cannot specify a range without a partition.


Additionally, you can define aggregate attributes:
* **aggregate**: SUM|AVG|MIN|FIRST|MAX|LAST|DEV|VAR|COUNT|ARRAY|ARRAYCAT. Some aggregates may not be supported by some databases by default and may need to be created. For example, FIRST and LAST are not supported out of the box in Postgres and are defined in the supporting Tilda SQL functions. ARRAY for example is not supported in SQLServer and may instead return a comma-separated concatenation of the data retrieved.
* **orderBy**: an optional array of 1 or more columns to order the results in the aggregate if applicable, e.g., first, last, array.
* **distinct**: true|false, false by default, indicating whether the results in the aggregate should be unique if applicable, e.g., first, last, array.
* **filter**: a boolean expression using SQL syntax that can be used to filter the results for an aggregate, for example, "\\"colA\\" > 10". The expression provided is used as is and can therefore make use of database-specific functionality. The filter feature is in and of itself not supported in all databases: it is in Postgres but not in SQLServer for example. Note that column names must be escaped properly.

:balloon: **NOTE**: Since you can use any valid code in the filter, Tilda can't validate it. If incorrect, you will get an error when migrating your schema and the view is created.

:balloon: **NOTE**: If you define an expression, it takes precedence, and any aggregate will operate over the final value.

:balloon: **NOTE**: Coalesce happens at the final level and will consume any value returned by an expression or an aggregate (or combination).

:balloon: **NOTE**: If you use aggregates, these must be defined last in the list of columns. Tilda will enforce this and will automatically handle any group-by clause in the final SQL based on the non-aggregate columns provided.

:balloon: **NOTE**: Window functions such as ROW_NUMBER, RANK, PERCENT_RANK, LEAD, LAG and NTH_VALUE are new to Tilda 2.1.

:balloon: **NOTE**: Although it is encouraged to use the standard names for each function, for consistency's sake, there are aliases available:
* **ROW_NUMBER**: ROW_NUM, ROWNUMBER, ROWNUM.
* **ARRAY_CAT**: ARRAYCAT.
* **PERCENT_RANK**: PERCENTRANK, PCT_RANK, PCTRANK, RANK_PERCENT, RANKPERCENT, RANK_PCT, RANKPCT.
* **NTH_VALUE**: NTH.
