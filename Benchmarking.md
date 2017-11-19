See motivations at [issue #13](https://github.com/datasets-br/sql-unifier/issues/13).  For all tests, 

```sql
DROP SCHEMA IF EXISTS bench1 CASCADE;
CREATE SCHEMA bench1;
-- ... do all ... drop schema.
```

## Disk-usage

Based on SQL-VIEWs `pgvw_class_usage` and `pgvw_nsclass_usage` of [step1-lib.sql](https://github.com/datasets-br/sql-unifier/blob/master/src/step1-lib.sql).

Examples from [v0.1.0](https://github.com/datasets-br/sql-unifier/releases/tag/v0.1.0), to compare "all in one array": 

* "datasets.world_cities" (id=12). 

   1. Check `dataset.big` disk-usage with this table. `CREATE TABLE bench1.world_cities_lite AS SELECT c FROM dataset.big WHERE source=12;`... Check usage with  `SELECT * FROM pgvw_class_usage WHERE nspname='bench1' AND relname LIKE 'world_cit%';`. Result: "table_size=2056 kB".

   2. Check "all rows in one JSONb-array". `CREATE TABLE bench1.world_cities_array AS SELECT JSONb_agg(c) as x FROM dataset.big WHERE source=12;`... Check usage with  `SELECT * FROM pgvw_class_usage WHERE nspname='bench1' AND relname LIKE 'world_cit%array';`. Result: "table_size=8192 bytes". So ~8Kb, them 8/2056 ~ **0,4%** of rows!

## Performance
Based  on EXPLAIN ANALYZE. 

* Same `bench1.world_cities_lite` and  `bench1.world_cities_array` tables. Do 3 times to average times.

   1. Check `world_cities_lite` performance with  `EXPLAIN ANALYZE SELECT * FROM bench1.world_cities_lite;`. Result: "Execution time: ~9 ms".

   2. Check `world_cities_array` performance with  `EXPLAIN ANALYZE SELECT  jsonb_array_elements(x) as x FROM bench1.world_cities_array;`. Result: "Execution time: ~25 ms".



