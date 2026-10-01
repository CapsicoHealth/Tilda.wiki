<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

# Indices

Indices define methods of optimized access for tables. One cay say they are preferred as they represent natural orderings of the data for optimized access. In Tilda, you can create:
* unique indices by specifying a list of 1 or more "columns"
* regular indices by also specifying an "orderBy" list of 1 or more columns
* indices that exist in the database (if the target database supports indices), or only at the application level with "db":true|false.
* partial indices (with a subwhere clause)

An object can define zero or more indices in its `indices` array:

```json
  // Within an Object definition, you can define any number of indices (or none).
  "indices": [
     // a unique index on externalId
    ,{ "name": "UniqueExternalId" , "columns": ["externalId"]                                 , "db": true  }
     // a regular index on customerRefnum, created desc
     { "name": "ByCustomerAndDate", "columns": ["customerRefnum"], "orderBy": ["created desc"], "db": true  }
     // an application-only (no database) "unique index"
    ,{ "name": "ApplicationSearch", "columns": ["status"]                                     , "db": false }
     // a partial unique index on id for rows where deleted is null
    ,{ "name": "AppId"            , "columns": ["id"], "subWhere":"deleted is null"           , "db": true  }
  ]
```

## Index Fields

- `name` (required): Index name. Tilda derives the final database identifier from the object and index names; the final name must fit the target database's identifier limits.
- `columns`: Columns that make up the index. A column may include an index modifier, as described below.
- `orderBy`: Optional ordered columns, with optional `asc` or `desc` direction. An index with one or more `orderBy` entries is non-unique. `columns` and `orderBy` may be used together.
- `db` (default `true`): Whether the index should be emitted as a database index. When `false`, it is application-level only. Physical index support and behavior depend on the target database.
- `cluster` (default `false`): Request clustering of the table on this index where supported. A clustered index must be a database index and cannot be partial.
- `nullsNotDistinct` (default `false`): Request unique-index semantics in which NULL values compare as not distinct, where supported.
- `subWhere`: Raw partial-index predicate.
- `subQuery`: Structured partial-index predicate. Use either `subWhere` or `subQuery`, not both.
- `details`: Optional backend-specific configuration for specialty indexes. The currently implemented specialty configuration is `vector`; see [VECTOR Indexes](#vector-indexes).

:balloon: **NOTE**: An index definition requires at least 1 column defined in either "columns" or "orderBy".

:balloon: **NOTE**: Tilda will not warn you if you create a frivolous index. For example, an index on a, b and another on a, b and c. Avoid creating more physical indices than needed as they do put extra weight in **all** insert/update/delete operations.

:balloon: **NOTE**: All objects must have at least one identity. That can be supplied via a [[Primary Key|Tilda JSON Syntax: Object Primary Key]], or a unique index. Tilda will enforce that either one or the other are defined. An object/table can of course have multiple identities.

:balloon: **NOTE**: Tilda will use regular indices for most cases, but will use text-based indices when dealing with collection of STRING values. In Postgres, this means using a gin index when the covered columns include a STRING collection.

## Column Modifiers

A column in `columns` may use the `lal` modifier for left-anchored `LIKE` searches:

```json
{ "name": "ByCodePrefix", "columns": ["code lal"], "db": true }
```

`lal` is valid only for STRING columns. PostgreSQL emits the corresponding `text_pattern_ops` operator class. It has no effect for an application-level index (`"db": false`).

## VECTOR Indexes

A VECTOR index is declared in the ordinary `indices` array. Its `columns` entry names the VECTOR column, and its database-specific configuration is supplied under `details`:

```json
{ "name": "EmbeddingByCosine", "columns": ["embedding"], "db": true,
  "details": [
     { "db": "postgres", "vector": { "distance": "cosine", "algorithm": "hnsw", "options": [
                                                                                   { "option": "m"              , "value": "16" }
                                                                                  ,{ "option": "ef_construction", "value": "200" }
                                                                                 ]
                                   }
     }
   ]
}
```

A VECTOR index may cover only one VECTOR column. Do not combine a VECTOR column with other index columns.

### Database Selection

Each `details` entry has:

- `db` (required): A registered database backend identifier, such as `postgres`, or `"*"` for a configuration shared by all databases.
- `vector`: The VECTOR-index settings for that backend.

Use either one wildcard entry or one or more database-specific entries. Do not mix `"*"` with named database entries. A backend may appear only once; aliases that resolve to the same backend count as duplicates. Backend-specific settings are selected and validated when generating for that backend.

For example, a wildcard entry can supply one configuration to all generation targets that support it:

```json
"details": [
  { "db": "*", "vector": { "distance": "euclidean", "algorithm": "ivfflat" } }
]
```

Alternatively, provide separate entries for the database targets that need different settings:

```json
"details": [
  { "db": "postgres" , "vector": { "distance": "cosine", "algorithm": "hnsw" } },
  { "db": "sqlserver", "vector": { "distance": "dot"   , "algorithm": "diskann" } }
]
```

The second entry illustrates the database-specific JSON shape only. It does not mean that Tilda currently generates SQL Server VECTOR indexes.

### PostgreSQL Settings

PostgreSQL is currently the implemented VECTOR-index generation target. Its `vector` object supports:

- `distance`: `euclidean`, `dot`, or `cosine`. The default is `euclidean`, mapped to pgvector's `vector_l2_ops`; `dot` maps to `vector_ip_ops`; `cosine` maps to `vector_cosine_ops`.
- `algorithm`: `ivfflat` or `hnsw`. The default is `ivfflat`.
- `options`: An array of `{ "option": "...", "value": "..." }` pairs. Values are strings, including numeric values. Option names are interpreted for the chosen algorithm.

Defaults and supported options:

| Algorithm | Options | Defaults |
| --- | --- | --- |
| `ivfflat` | `lists` | `lists` = `1000` |
| `hnsw` | `m`, `ef_construction` | `m` = `16`; `ef_construction` = `200` |

Option values must be positive integers. Options not supported by the selected algorithm, duplicate options, unsupported algorithms, and unsupported distances cause PostgreSQL code generation to fail with a diagnostic.

Settings can be omitted to use defaults. If a `details` array is supplied for a PostgreSQL VECTOR index, it must select a PostgreSQL or wildcard entry containing a `vector` object. Missing or mismatched configuration is reported during code generation.

### Backend Support

Database-specific `details` describe configuration; they do not imply that every backend implements the configured index type. PostgreSQL VECTOR-index DDL is supported. BigQuery VECTOR-index DDL and metadata/migration support are not implemented; generating a BigQuery VECTOR index currently fails explicitly rather than silently ignoring it. Ordinary BigQuery indexes are not emitted as physical database indexes.

## Index Templates

Realized-view `indexTemplates` use the same index-template fields, including `details`. The selected configuration is copied to the realized index and validated by the target backend during code generation.

## Examples and Notes

A regular non-unique index can combine leading columns and sort columns:

```json
{
  "name": "ByCustomerAndDate",
  "columns": ["customerRefnum"],
  "orderBy": ["created desc"],
  "db": true
}
```

A unique index can be declared with `columns` and no `orderBy`:

```json
{
  "name": "UniqueExternalId",
  "columns": ["externalId"],
  "db": true
}
```

An application-level index remains available to generated application logic/documentation but is not emitted as a physical index:

```json
{
  "name": "ApplicationSearch",
  "columns": ["status"],
  "db": false
}
```

Index options are backend-specific. Do not assume that an algorithm, metric, or option accepted by one database has an equivalent meaning on another database. Query APIs for VECTOR similarity search are separate from index definition and are not described here.
