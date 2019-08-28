<-- [[View Syntax|Tilda JSON Syntax: Views]]

# Joins
In most cases, Tilda will be able to automatically deduce which joins are needed when pulling together multiple tables. For example, if you join Table A with Table B and A has a foreign key to B, Tilda will automatically use that: if the column is null, it will do a left join and if the column is not null, it will do an inner join.
```javascript
      ,"joins": [
          { "object": "com.myCo.patients.data.Patients.Patient", "joinType": "LEFT", "on": [ { "db":"*", "clause":"OasisEndPointAnswerPivotView.\"visitGroupRefnum\" = HomeHealthEpisodesView.\"vgRefnum\"" } ] }
         ,{ "object": "com.myCo.patients.data"           , "joinType": "LEFT", "on": [ { "db":"*", "clause":"EpisodeVisitDetailsView.\"visitGroupRefnum\" = HomeHealthEpisodesView.\"vgRefnum\"" } ] }
         ,{ "object": "EpisodeMedicalOrdersView"                                               , "joinType": "LEFT", "on": [ { "db":"*", "clause":"EpisodeMedicalOrdersView.\"vgRefnum\" = HomeHealthEpisodesView.\"vgRefnum\"" } ] }
        ]

```

The main fields are:
* **subWhereX**: The where clause definition.
* **clause**: a fragment of SQL that would work in a where clause.
* **description**: An HTML fragment for the description of what the filter does.

:balloon: **NOTE**: Automatic joins are deduced based on the order of the defined columns.
