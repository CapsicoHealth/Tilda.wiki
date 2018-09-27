Tilda provides a number of database-side functions for a variety of purposes, in particular:
- provide helper functions for some common tasks
- provide a layer of common functions to unify some functionality across multiple databases (work in progress as the framework is still heavily based on PostgreSQL).

:balloon: **NOTE**: For PostgreSQL, the functions are defined in the files [PostgreSQL.helpers-start.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-start.sql) and [PostgreSQL.helpers-end.sql](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/stores/PostgreSQL.helpers-end.sql). You can check the full source there.

# "Multi" Like
You can write a query like this:
```sql
select * 
  from VNAHGEDW_DIMS.assessmentquestionanswer_view
 where assmtques_longcode like 'M1306%'
    or assmtques_longcode like 'M1322%'
    or assmtques_longcode like 'M1311%'
    or assmtques_longcode like 'M1330%'
    or assmtques_longcode like 'M1340%'
    or assmtques_longcode like 'M1350%'
 order by assmtans_longcode, assmttyp_id, assmttyp_vercode
```
Or you can use the helper function Tilda.Like and write the query like this:
```sql
select * 
  from VNAHGEDW_DIMS.assessmentquestionanswer_view
 where Tilda.like(assmtques_longcode, ARRAY['M1306%', 'M1322%', 'M1311%', 'M1330%'
                                           ,'M1340%', 'M1350%'
                                           ])
 order by assmtans_longcode, assmttyp_id, assmttyp_vercode
```
:balloon: **NOTE**: This example is using the syntax of PostgreSQL, which supports Arrays.

# Array In
A simple set of functions to help with the sometimes awkward syntax of PostgreSQL operators. There are 3 functions that allow to test if elements of one array are included in another array.
```sql
select Tilda.In(ARRAY[1,2,3], ARRAY[2,3]);  -- For INTEGER and BIGINT
select Tilda.In(ARRAY['a','b','c'], ARRAY['a','b']);  -- For TEXT

```

# Type conversion and coalesce combined
Often you have data in one type and need to convert into another type. Type conversion in PostgreSQL are easy:
```sql
select '2017-07-14'::DATE;
select '12345'::INTEGER;
```
But what if you need to convert from an unknown data source? Using the ::TYPE syntax will throw an error if the value is not convertible. The following query will fail.
```sql
select '2017-14-78'::DATE;
```
We created a series of helper functions to make this simpler for INT, DATE, DOUBLE, FLOAT:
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
```
Finally, all those functions can take up to 3 values and work similarly to coalesce:
```sql
select Tilda.toDate('2017-14-78', null, '2017-12-10', '1789-07-14'); -- 2017/12/10
select Tilda.toDate('2017-14-78', null, 'abba', '1789-07-14'); -- 1789/07/14
```
# Duration helpers
## Tilda.age
- Parameters: timestamp with time zone, timestamp with time zone
  - The starting and ending timestamps, for example, date of birth and date of death.
- Return: double precision
  - The number of years, including fraction. For example, an 18-month old infant will have an age of 1.5y.
## Tilda.ageBetween
- Parameters: Timestamp with time zone, timestamp with time zone, double precision, double precision
  - The start and end dates, and the start and end ranges to test for.
- Return: boolean
  - Whether the age (as would have been calculated by the Tilda.age function), falls within the range provided, with the outer bound excluded, i.e., x <= age < y.
## Tilda.daysBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Returns: integer
  - The number of days between the 2 dates, without considering the midnight rule. So the days between 2017-01-01 and 2017-01-01 is 1 day.
## Tilda.daysBetween
- Parameters: timestamp with time zone, timestamp with time zone, boolean
  - Start and end date, and whether the midnight rule should be considered or not (true/false)
- Returns: integer
  - The number of days between the 2 dates, based on whether the midnight rule is considered or not.
  - Days between 2017-01-01 and 2017-01-01 with midnight = false is 1 day.
  - Days between 2017-01-01 and 2017-01-01 with midnight = true is 0 day.
## Tilda.monthsBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of months (with fraction) between the 2 dates, so the diff between 2017-03-01 and 2017-03-15 is 0.5 months.
## Tilda.quartersBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of quarters (with fraction) between the 2 dates, so the diff between 2017-03-01 and 2017-04-01 is 0.3333 quarters.
## Tilda.yearsBetween
- Parameters: timestamp with time zone, timestamp with time zone
  - Start and end dates
- Return: double precision
  - The number of years (with fraction) between the 2 dates.

# First/Last aggregates
An implementation is provided for FIRST/LAST aggregates.
```sql
select FIRST("dateOfBirth") as "eldestDob"
     , LAST("dateOfBirth) "youngestDob"
  from Persons
order by "dateOfBirth" desc
```
