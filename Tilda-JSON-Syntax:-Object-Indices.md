<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

# Indices
Indices define methods of optimized access for tables....

```javascript
// Within an Object definition, you can define any number of foreign keys (or none).
 "indices":[
      { "name":"Blah", "srcColumns":["colA", "ColB"], "db":true|false }
  ]

```
The fields are:
* **name**: The name of the foreign key (most database support naming foreign keys)
* **srcColumns**: A list of 1 or more columns in the Object that represent the foreign key


<BR>

:balloon: **NOTE**: Tilda will not tell you if you create a frivolous index.
