See motivations at [issue #13](https://github.com/datasets-br/sql-unifier/issues/13).  For all tests, 

```sql
DROP SCHEMA IF EXISTS bench1 CASCADE;
CREATE SCHEMA bench1;
-- ... do all ... drop schema.
```

Examples from [v0.1.0](https://github.com/datasets-br/sql-unifier/releases/tag/v0.1.0), to compare "all in one array": `select * from dataset.vmeta_summary`,

id  |             urn              |          pkey          | lang | n_cols | n_rows 
----|------------------------------|------------------------|------|--------|--------
 15 | datasets-br:br_city_codes    | state/lexLabel         | pt   |      9 |   5570
 11 | datasets:country_codes       |                        |      |     56 |    250
 12 | datasets:world_cities        | geonameid              |      |      4 |  23018
  1 | lexml:autoridade             | id                     | pt   |      9 |    601

```sql
CREATE TABLE bench1.br_city_codes AS 
  SELECT c FROM dataset.big WHERE source=15; -- 5570
CREATE TABLE bench1.br_city_codes_vw AS 
  SELECT * FROM dataset.vw_br_city_codes; -- 5570
CREATE TABLE bench1.br_city_codes_array AS 
  SELECT jsonb_agg(c) as x FROM dataset.big WHERE source=15; -- 1

CREATE TABLE bench1.country_codes AS 
  SELECT c FROM dataset.big WHERE source=11; -- 250
CREATE TABLE bench1.country_codes_vw AS 
  SELECT * FROM dataset.vw_country_codes; -- 250
CREATE TABLE bench1.country_codes_array AS 
  SELECT jsonb_agg(c) as x FROM dataset.big WHERE source=11; -- 1

CREATE TABLE bench1.world_cities AS 
  SELECT c FROM dataset.big WHERE source=12; -- 23018
CREATE TABLE bench1.world_cities_vw AS 
  SELECT * FROM dataset.vw_world_cities; -- 23018
CREATE TABLE bench1.world_cities_array AS 
  SELECT jsonb_agg(c) as x FROM dataset.big WHERE source=12; -- 1

CREATE TABLE bench1.autoridade AS 
  SELECT c FROM dataset.big WHERE source=1; -- 601
CREATE TABLE bench1.autoridade_vw AS 
  SELECT * FROM dataset.vw_world_cities; -- 601
CREATE TABLE bench1.autoridade_array AS 
  SELECT jsonb_agg(c) as x FROM dataset.big WHERE source=1; -- 1
```

## Disk-usage

Based on SQL-VIEWs `pgvw_class_usage` and `pgvw_nsclass_usage` of [step1-lib.sql](https://github.com/datasets-br/sql-unifier/blob/master/src/step1-lib.sql).

Example:  `SELECT * FROM pgvw_class_usage WHERE nspname='bench1' AND relname LIKE 'world_cit%';`. Result: "table_size=8192 bytes" for *world_cities_array* (one array) and "2056 kB" for *world_cities* (many rows).

RESULTS:

relname       | total_bytes | table_bytes | table_size | percent
--------------|-------------|-------------|------------|------
autoridade          |      262144 |      253952 | 248 kB| 100%
autoridade_vw       |     1531904 |     1523712 | 1488 kB| 600%?
autoridade_array    |       65536 |        8192 | 8192 bytes| ~3%
br_city_codes       |      761856 |      753664 | 736 kB| 100%
br_city_codes_vw    |      606208 |      598016 | 584 kB| 79%
br_city_codes_array |      262144 |        8192 | 8192 bytes| ~1%
country_codes       |      204800 |      196608 | 192 kB| 100%
country_codes_vw    |      155648 |      147456 | 144 kB| 75%
country_codes_array |      106496 |        8192 | 8192 bytes| ~4%
world_cities   |     2113536 |     2105344 | 2056 kB| 100%
world_cities_vw     |     1531904 |     1523712 | 1488 kB| 72%
world_cities_array  |      507904 |        8192 | 8192 bytes| ~0.4%

Where  8192 bytes ~ 8Kb.


## Performance
Based  on EXPLAIN ANALYZE. 

* Same `bench1.world_cities_lite` and  `bench1.world_cities_array` tables. Do 3 times to average times.

   1. Check `world_cities_lite` performance with  `EXPLAIN ANALYZE SELECT * FROM bench1.world_cities_lite;`. Result: "Execution time: ~9 ms".

   2. Check `world_cities_array` performance with  `EXPLAIN ANALYZE SELECT  jsonb_array_elements(x) as x FROM bench1.world_cities_array;`. Result: "Execution time: ~25 ms".

