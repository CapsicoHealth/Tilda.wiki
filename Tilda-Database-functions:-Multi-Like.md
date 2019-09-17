[[<-- Common Helper Database Functions|Tilda Common Helper Database Functions]]

Source code in [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql)

# Multi Like

You can write a query like this:
```sql
select * 
  from some_table
 where some_col like 'M1330%'
    or some_col like 'M1340%'
    or some_col like 'M1350%'
```
Or you can use the helper function Tilda.Like and write the query like this:
```sql
select * 
  from some_table
 where Tilda.like(some_col , ARRAY['M1330%','M1340%','M1350%'])
```
There is an overload of the function for Array Values as well if any value in the first array is matched by any value in the second array.
```sql
select Tilda.like(ARRAY['ABC','123'], ARRAY['%B%','%3%'])
```
There is an iLike variant that does case-insensitive matches.
```sql
select Tilda.ilike(ARRAY['ABC','123'], ARRAY['%b%','%3%'])
```

:balloon: **NOTE**: These example is using the syntax of PostgreSQL, which supports Arrays.