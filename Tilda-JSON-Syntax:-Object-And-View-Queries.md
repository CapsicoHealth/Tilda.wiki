<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Queries
Queries allow you to specify more complex where clauses declaratively and have Tilda generate the appropriate glue code to retrieve one or more record from the database.
```javascript
// Within an Object or view definition, you can define any number of queries (or none).
,"queries": [
   { "name"  : "TemplateRefnum",
     "description": "Get documents by template refnum",
     "from"  : [], 
     "wheres": [
         { "db": "*", "clause": "templateRefnum=?() }
      ],
   }

  ,{ "name"  : "TemplateId",
     "description": "Search by bundle and cohort name",
     "from"  : ["com.myCo.documents.data.Docs.Template"], 
     "wheres": [
         { "db": "*", "clause": "Document.templateRefnum = Template.refnum and templateNname like '%?()%'" }
      ],
     "orderBy": ["lastUpdated desc" ]
   }
]
```

