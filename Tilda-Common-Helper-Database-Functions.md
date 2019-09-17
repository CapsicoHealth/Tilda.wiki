Tilda provides a number of database-side functions for a variety of purposes, in particular:
- provide helper functions for some common tasks
- provide a layer of common functions to unify some functionality across multiple databases (work in progress as the framework is still heavily based on PostgreSQL).

The features provided are:
- [[Multi Like|Tilda Database functions: Multi Like]]
- [[Array In|Tilda Database functions: Array In]]
- [[Type Conversion|Tilda Database functions: Type Conversion]]
- [[Duration helpers |Tilda Database functions: Duration]]
- [[Aggregates|Tilda Database functions: Aggregates]]
- [[Array Converters|Tilda Database functions: Array Converters]]
- [[Schema/DDL Management|Tilda Database functions: Schema/DDL Management]]
- [[Sizing|Tilda Database functions: Sizing]]

Additionally, Tilda provides some additional table-based features to support some of its activities:
- Key Management
- Mappings
- Logging

:balloon: **NOTE**: For PostgreSQL, the functions are defined in the files [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql) and [PostgreSQL.helpers-end.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-end.sql). You can check the full source there.

