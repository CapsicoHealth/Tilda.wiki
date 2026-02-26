<-- [[Main Schema Syntax|Tilda JSON Syntax]]

# Conventions
Tilda defines a variety of conventions spanning names of automated columns such as primary keys or OCCs. There are also conventions used in naming columns that are generally encouraged but not enforced. With this schema-level definition, you can override or extend conventions and enforce them across a schema.

```json
,"conventions": {
    "sameAs"                : "org.example.mypackage.MySchema"
   ,"primaryKeyName"        : "refnum"
   ,"createdName"           : "created"
   ,"lastUpdatedName"       : "lastUpdated"
   ,"deletedName"           : "deleted"
   ,"foreignKeyNamePostfix" : ""
   ,"columnNamingConvention": "NONE | CAMEL_CASE_JS | UNDERSCORE_LOWER_DB"
   ,"caseSensitiveColumns"  : true
   ,"defaultMode"           : "NORMAL | DB_ONLY | CODE_ONLY | NONE"
   ,"defaultLC"             : "NORMAL | READONLY | WORM"
   ,"defaultTzMode"         : "COLUMN | COLUMN_NO_TZ | ROW | ROW_NO_TZ"
   ,"tzRowName"             : "rowTZ"
  }
```

> **Note:** When `sameAs` is specified, the fields `primaryKeyName`, `createdName`, `lastUpdatedName`,
> `deletedName`, `foreignKeyNamePostfix`, `columnNamingConvention`, and `tzRowName` are **inherited** from
> the referenced schema and **cannot** be redefined here. Only the `default*` fields
> (`defaultMode`, `defaultLC`, `defaultTzMode`) may be overridden.

---

## Field Reference

- **`sameAs`** — References another schema's conventions block (using `package.schema` syntax, e.g.
  `"org.example.codesmaster.data.CodesMaster"`). When set, all structural convention fields are
  copied from the target schema to enforce cross-schema standardization. Only the `default*` fields
  may be overridden locally.

- **`primaryKeyName`** — The column name to use for the auto-generated primary key on every object
  in this schema. Defaults to `refnum`.

- **`createdName`** — The column name for the auto-generated "record created" timestamp.
  Defaults to `created`. Must be defined together with `lastUpdatedName` and `deletedName` — either
  all three are specified or none.

- **`lastUpdatedName`** — The column name for the auto-generated "last updated" timestamp.
  Defaults to `lastUpdated`. Must be defined together with `createdName` and `deletedName`.

- **`deletedName`** — The column name for the auto-generated "soft-delete" timestamp.
  Defaults to `deleted`. Must be defined together with `createdName` and `lastUpdatedName`.

- **`foreignKeyNamePostfix`** — A string appended to foreign-key constraint names generated for
  this schema. Defaults to an empty string (no postfix).

- **`columnNamingConvention`** — Enforces a naming pattern on all column names within this schema.
  Defaults to `NONE` (no enforcement). Valid values:
  - `NONE` — No convention enforced.
  - `CAMEL_CASE_JS` — Java/JavaScript camelCase style: `[a-z][a-zA-Z0-9]+`
    (e.g. `nameFirst`, `dbType`).
  - `UNDERSCORE_LOWER_DB` — Database-style lowercase with underscores: `[a-z][a-z0-9_]+`
    (e.g. `name_first`, `db_type`).

- **`caseSensitiveColumns`** — When `true` (the default), column name comparisons during parsing
  and validation are case-sensitive. Set to `false` to allow case-insensitive matching.

- **`defaultMode`** — The default code/DB artifact generation mode applied to every object in
  this schema unless overridden at the object level. Valid values:
  - `NORMAL` — Both database and code artifacts are generated *(default)*.
  - `DB_ONLY` — Only database-side artifacts are generated; no Java/code output.
  - `CODE_ONLY` — Only code-side artifacts are generated; nothing is created in the DB.
    Forces `defaultLC` to `READONLY`.
  - `NONE` — No code or database assets are generated. The object exists purely as metadata
    (e.g. to map to an external table or view not managed by Tilda).

- **`defaultLC`** — The default lifecycle applied to every object in this schema unless overridden.
  If `defaultMode` is `CODE_ONLY`, this is automatically forced to `READONLY`. Valid values:
  - `NORMAL` — A normal, fully mutable object with create, read, update, and delete support.
  - `READONLY` — No create, update, delete, or setter code is generated. The object is assumed
    to be populated externally.
  - `WORM` — Write-Once-Read-Many: the object can be created by the application but cannot be
    updated afterwards (useful for audit logs).

- **`defaultTzMode`** — Controls how timezone information is stored for date-time columns across
  all objects in this schema. Defaults to `COLUMN`. Valid values:
  - `COLUMN` — One TZ column is generated **per** `DATETIMEZ` (date-time with timezone) column
    *(default)*.
  - `COLUMN_NO_TZ` — One TZ column is generated per plain `DATETIME` (no timezone) column.
  - `ROW` — A single TZ column is generated **per row** covering all `DATETIMEZ` columns.
  - `ROW_NO_TZ` — A single TZ column is generated per row covering all plain `DATETIME` columns.

- **`tzRowName`** — The column name used for the row-level timezone column when `defaultTzMode`
  is `ROW` or `ROW_NO_TZ`. Defaults to `rowTZ`.
  > **Note:** The per-column TZ postfix (`TZ`) is hard-coded and cannot be customized, as it is
  > used in contexts outside Tilda where any customization would be unknown.
