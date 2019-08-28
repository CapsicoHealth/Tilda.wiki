<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Where Clauses
Views often specify a where clause to filter the final results. A where clause looks like the following:
```javascript

```

The main fields are:
* **sameAs**: the mandatory source of the column, which could come from a Table or another View. the format is <package_name>.<schema_name>.<table_name|view_name>.<column_name>. If referencing a column in the same schema as the defined view, <package_name>.<schema_name> doesn't need to be specified.
