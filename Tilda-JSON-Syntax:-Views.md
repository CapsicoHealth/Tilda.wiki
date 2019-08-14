<-- [[Main Schema Syntax|Tilda JSON Syntax]]

# Views
Views .....

## Main Outline
Views are defined as follows:
```javascript
{ "name":"Organization"
 ,"occ":true
 ,"dbOnly":true
 ,"lc":"NORMAL"
 ,"description": "blah blah"
 ,"columns":[
   ],
 ,"primary": { "autogen":false, "columns": ["id"] }
 ,"foreign": [
   ]
 ,"indices":[ 
   ]
 ,"outputMaps":[
   ],
}
```

The fields are:
* **name**: the name of the object, mapping effectively to the name of the Table in the database.
