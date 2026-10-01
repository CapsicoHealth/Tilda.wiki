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
   { "db": "postgres", "vector": { "distance": "cosine", "algorithm": "hnsw" } }
  ,{ "db": "bigquery", "vector": { "distance": "cosine", "algorithm": "ivf", "options": [
                                                                                { "option": "num_lists", "value": "1000" }
                                                                              ]
                                 }
   }
]
```

:balloon: **NOTE**: As of this writing, Tilda only supports Postgresql and BigQuery and therefore, vector indices only for those database backends.





### PostgreSQL Settings

PostgreSQL is currently a valid implemented VECTOR-index generation target. Its `vector` object supports:

- `distance`: `euclidean`, `dot`, or `cosine`. The default is `euclidean`, mapped to pgvector's `vector_l2_ops`; `dot` maps to `vector_ip_ops`; `cosine` maps to `vector_cosine_ops`.
- `algorithm`: `ivfflat` or `hnsw`. The default is `ivfflat`.
- `options`: An array of `{ "option": "...", "value": "..." }` pairs. Values are strings, including numeric values. Option names are interpreted for the chosen algorithm.

:balloon: **NOTE**: If you are defining an index over a vector column, `details` must be provided or an error will occur. To use all default, do the following:
```json
"details": [
  { "db": "postgres", "vector": { } },
  { "db": "bigquery", "vector": { } }
]
```


#### pgvector Index Methods and Operator Classes

The following is the native pgvector v0.8.7 index-method matrix. Each operator class selects the distance used by queries against that index. `<#>` is negative inner product, as PostgreSQL index scans order ascending.

| Method | Indexed value type | Operator classes and distances |
| --- | --- | --- |
| `hnsw` | `vector` (up to 2,000 dimensions) | `vector_l2_ops` (L2, `<->`); `vector_ip_ops` (inner product, `<#>`); `vector_cosine_ops` (cosine, `<=>`); `vector_l1_ops` (L1, `<+>`) |
| `hnsw` | `halfvec` (up to 4,000 dimensions) | `halfvec_l2_ops` (L2); `halfvec_ip_ops` (inner product); `halfvec_cosine_ops` (cosine); `halfvec_l1_ops` (L1) |
| `hnsw` | `bit` (up to 64,000 dimensions) | `bit_hamming_ops` (Hamming, `<~>`); `bit_jaccard_ops` (Jaccard, `<%>`) |
| `hnsw` | `sparsevec` (up to 1,000 non-zero elements) | `sparsevec_l2_ops` (L2); `sparsevec_ip_ops` (inner product); `sparsevec_cosine_ops` (cosine); `sparsevec_l1_ops` (L1) |
| `ivfflat` | `vector` (up to 2,000 dimensions) | `vector_l2_ops` (L2, `<->`); `vector_ip_ops` (inner product, `<#>`); `vector_cosine_ops` (cosine, `<=>`) |
| `ivfflat` | `halfvec` (up to 4,000 dimensions) | `halfvec_l2_ops` (L2); `halfvec_ip_ops` (inner product); `halfvec_cosine_ops` (cosine) |
| `ivfflat` | `bit` (up to 64,000 dimensions) | `bit_hamming_ops` (Hamming, `<~>`) |

Native index-build options and defaults are:

| Method | Index options | pgvector defaults |
| --- | --- | --- |
| `hnsw` | `m`, `ef_construction` | `m` = `16`; `ef_construction` = `64` |
| `ivfflat` | `lists` | `lists` = `100` |

#### Tilda PostgreSQL VECTOR Configuration

Tilda's structured `details.vector` generator currently supports only the `vector` operator classes and the `euclidean`, `dot`, and `cosine` distances, for either `hnsw` or `ivfflat`. The additional pgvector value types, operator classes, and distances in the native matrix above are pgvector capabilities; they are not currently selectable through this Tilda configuration.

Tilda accepts only the index-build options listed for each method. Option values must be positive integers. Options not supported by the selected method, duplicate options, unsupported methods, and unsupported distances cause PostgreSQL code generation to fail with a diagnostic.

| Tilda method | Tilda distance choices | Tilda options | Tilda defaults when omitted |
| --- | --- | --- | --- |
| `ivfflat` (default) | `euclidean`, `cosine`, `dot` | `lists` | `distance` = `euclidean`; `lists` = `1000` |
| `hnsw` | `euclidean`, `cosine`, `dot` | `m`, `ef_construction` | `distance` = `euclidean`; `m` = `16`; `ef_construction` = `200` |

Settings can be omitted to use Tilda's defaults. If a `details` array is supplied for a PostgreSQL VECTOR index, it must select a PostgreSQL or wildcard entry containing a `vector` object. Missing or mismatched configuration is reported during code generation.

pgvector native reference: [v0.8.7 README](https://github.com/pgvector/pgvector/blob/v0.8.7/README.md)






### BigQuery Settings

BigQuery supports IVF and TreeAH vector indexes. In BigQuery DDL these are selected with `index_type = 'IVF'` or `index_type = 'TREE_AH'`; distance types are `EUCLIDEAN`, `COSINE`, and `DOT_PRODUCT`. A Tilda configuration can describe those native choices using the generic fields as follows:

- `algorithm`: `ivf` for BigQuery `IVF`, or `tree_ah` for BigQuery `TREE_AH`.
- `distance`: `euclidean`, `cosine`, or `dot`, corresponding to BigQuery `EUCLIDEAN`, `COSINE`, or `DOT_PRODUCT`.
- `options`: BigQuery's `ivf_options` or `tree_ah_options` can be represented as string values containing JSON. For example, IVF's `num_lists` is nested inside the `ivf_options` JSON value.






## Index Templates

Realized-view `indexTemplates` use the same index-template fields, including `details`. The selected configuration is copied to the realized index and validated by the target backend during code generation.

