


Additionally, you can define aggregate attributes:
* **aggregate**: SUM|AVG|MIN|FIRST|MAX|LAST|DEV|VAR|COUNT|ARRAY|ARRAYCAT. Some aggregates may not be supported by some databases by default and may need to be created. For example, FIRST and LAST are not supported out of the box in Postgres and are defined in the supporting Tilda SQL functions. ARRAY for example is not supported in SQLServer and may instead return a comma-separated concatenation of the data retrieved.
* **orderBy**: an optional array of 1 or more columns to order the results in the aggregate if applicable, e.g., first, last, array.
* **distinct**: true|false, false by default, indicating whether the results in the aggregate should be unique if applicable, e.g., first, last, array.
* **filter**: a boolean expression using SQL syntax that can be used to filter the results for an aggregate, for example, "\\"colA\\" > 10". The expression provided is used as is and can therefore make use of database-specific functionality. The filter feature is in and of itself not supported in all databases: it is in Postgres but not in SQLServer for example. Note that column names must be escaped properly.

:balloon: **NOTE**: Since you can use any valid code in the filter, Tilda can't validate it. If incorrect, you will get an error when migrating your schema and the view is created.

:balloon: **NOTE**: If you define an expression, it takes precedence, and any aggregate will operate over the final value.

:balloon: **NOTE**: Coalesce happens at the final level and will consume any value returned by an expression or an aggregate (or combination).

:balloon: **NOTE**: If you use aggregates, these must be defined last in the list of columns. Tilda will enforce this and will automatically handle any group-by clause in the final SQL based on the non-aggregate columns provided.
