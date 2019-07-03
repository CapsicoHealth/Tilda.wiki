<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

# Primary Keys
Primary keys are a way to define the identity of an object, either through a numeric value (a surrogate key), or a collection of columns representing a more natural identify of an object. Another way to define identities is to use [[Unique Indices|Tilda JSON Syntax: Object Indices]].

```javascript
// Within an Object definition, you can define an automatic key
 "primary": { "autogen":"true, "keyBatch":500 }

// You can also define a key explicitly
 "primary": { "autogen":"false, "columns":["colA", "colB", "colC"] }

```
The fields are:
* **autogen**: the mandatory name of the column.
  * blah blah blah blah
