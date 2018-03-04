A [didactic reference](https://stackoverflow.com/q/15415446/287948) for [crosstab](https://www.postgresql.org/docs/current/static/tablefunc.html) operations:

```sql
 CREATE TEMP TABLE t4 (
  timeof   timestamp
 ,entity    character
 ,status    integer
 ,ct        integer);

 INSERT INTO t4 VALUES 
  ('2012-01-01', 'a', 1, 1)
 ,('2012-01-01', 'a', 0, 2)
 ,('2012-01-02', 'b', 1, 3)
 ,('2012-01-02', 'c', 0, 4);

-- EXAMPLE-1
 SELECT * FROM crosstab(
     'SELECT timeof, entity, status, ct
      FROM   t4
      ORDER  BY 1,2,3'
     ,$$VALUES (1::text), (0::text)$$)
 AS ct ("Section" timestamp, "Attribute" character, "1" int, "0" int);

-- EXAMPLE-2
SELECT * FROM crosstab(
      'SELECT entity, timeof, status, ct
       FROM   t4
       ORDER  BY 1'
      ,'VALUES (1), (0)')
 AS ct (
    "Attribute" character
   ,"Section" timestamp
   ,"status_1" int
   ,"status_0" int)
;
```
### Building a tabular JSON 
The aim is to use JSONb array (1 row with all dataset)... But is interesting to see also the single-JSON-array and JSON-objects convertion:

```sql
CREATE TABLE jobjs as  -- setof json objects
  SELECT to_jsonb(t4) FROM  t4;
CREATE TABLE jarrs as  -- setof json arrays
  SELECT json_build_array(timeof, entity, status, ct) as r FROM  t4; 
```
We can the aimed obtaim the full array by `SELECT to_jsonb(array_agg(r)) as j_array FROM  jarrs`. 
By other hand, `jobjs` is the simplest and not need previous knowledge about column names (imagine 100 or more columns), so another strategy is to build a function that build the JSONb array from any table.

### Example 1

Section       | Attribute | 1 | 0 
---------------------|-----------|---|---
 2012-01-01 00:00:00 | a         | 1 | 2
 2012-01-02 00:00:00 | b         | 3 | 4

### Example 2

Attribute |       Section       | status_1 | status_0 
-----------|---------------------|----------|----------
 a         | 2012-01-01 00:00:00 |        1 |        2
 b         | 2012-01-02 00:00:00 |        3 |         
 c         | 2012-01-02 00:00:00 |          |        4

## The JSON transpose
See [ref1](https://stackoverflow.com/questions/44209460/how-to-transpose-two-dimension-arrays-in-postgresql) and [ref2](https://dba.stackexchange.com/questions/46739/transpose-two-dimensional-array-from-n-rows-to-2-columns) for usual array algorithm for transpose.
 
### Example-0

### Example-1

### Example-2
