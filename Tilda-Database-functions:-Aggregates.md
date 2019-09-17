[[<-- Common Helper Database Functions|Tilda Common Helper Database Functions]]

Source code in [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql)

# Aggregates
Postgres lacks some common aggregates out of the box. However, implementing them is easy!

## First/Last
An implementation is provided for FIRST/LAST aggregates.
```sql
select company
     , FIRST("dateOfBirth") as "eldestDob"
     , LAST("dateOfBirth) "youngestDob"
  from Employee
group by company
order by "dateOfBirth" desc
```

## Array Concatenation

```sql
select company
     , FIRST("dateOfBirth") as "eldestDob"
     , LAST("dateOfBirth) "youngestDob"
  from Employee
group by company
order by "dateOfBirth" desc
```

