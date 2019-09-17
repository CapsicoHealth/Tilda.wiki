[[<-- Common Helper Database Functions|Tilda Common Helper Database Functions]]

Source code in [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql)

# Array Converters
Postgres support powerful Array capabilities, but many external tools (such as open source ETL solutions Pentaho Kettle or Talend) don't. For this to work, we need automatic conversions from arrays to strings and vice-versa. This happend transparently.

```sql
-- need better examples here!
TILDA.strToArray(text);
TILDA.strToArray(varchar)
TILDA.StrNativeArrayToArray(text) returns text[]
```
