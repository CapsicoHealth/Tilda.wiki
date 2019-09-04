<-- [[View Columns|Tilda JSON Syntax: View Columns]]

<-- [[View Columns|Tilda JSON Syntax: View Columns]]

# Tilda Short Expressions
When defining view columns or pivot columns, you can also define short expressions which is useful to cast results into different types for example, or simply transform some value. The attributes are:
* **expression**: "?::DATE" where "?" will be substituted for the column referenced. Any SQL fragment resulting in a value is allowed and can therefore make use of database-specific functionality.
* **type**: A type for the resulting value which may be different from the original column's type. See the [[Tilda Type System|Tilda Type System]].

:balloon: **NOTE**:  Since you can use any valid SQL code in the expression, Tilda can't validate that the type definition is correct. If incorrect, you will get an error when migrating your schema and the view is created, or wose possibly, an error at runtime. Make sure you test properly.
