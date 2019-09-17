[[<-- Common Helper Database Functions|Tilda Common Helper Database Functions]]

Source code in [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql)

# Type Conversion
Often you have data as a string and need to convert into another type. Type conversion in PostgreSQL are easy:
```sql
select '2017-07-14'::DATE;
select '12345'::INTEGER;
```
But what if you need to convert from an unknown data source? Using the ::TYPE syntax will throw an error if the value is not directly convertible. The following query will fail.
```sql
select '2017-14-78'::DATE;
```
We created a series of helper functions to make this simpler for INT, DATE, DOUBLE, FLOAT, BOOL:
```sql
select '2017-14-78'::DATE; -- error
select Tilda.toDate('2017-14-78', '1789-07-14'); -- 1789/07/14

select Tilda.toInt('abc', null); -- null
select Tilda.toInt('abc', 0); -- 0
select Tilda.toInt('123', -1); -- 123
select Tilda.toInt('123.4', -1); -- -1

select Tilda.toDouble('123.4', 0); -- 123.4
select Tilda.toDouble('abc', null); -- null
select Tilda.toDouble('abc', 0); -- 0
select Tilda.toDouble('1e+05', 0); -- 100000
select Tilda.toDouble('1e+999', 0); -- 0

select Tilda.toBool('Y', null); -- true
select Tilda.toBool('no', null); -- false
select Tilda.toBool('123', false); -- false

select Tilda.toBoolInt('Y', null); -- 1
select Tilda.toBoolInt('no', null); -- 0
select Tilda.toBoolInt('123', -1); -- -1
```
:balloon: **NOTE**: For boolean String representations, see [PostgreSQL Boolean Documentation](https://www.postgresql.org/docs/11/datatype-boolean.html).

Finally, all those functions can take up to 3 values and work similarly to coalesce:
```sql
select Tilda.toDate('2017-14-78', null, '2017-12-10', '1789-07-14'); -- 2017/12/10
select Tilda.toDate('2017-14-78', null, 'abba', '1789-07-14'); -- 1789/07/14
```
