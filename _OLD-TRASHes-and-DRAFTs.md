## Remembers
* Transform intenal dataset hierarchy representation (pointerns) into JSON: 
    1. lead() and lag() as lateral, https://stackoverflow.com/a/24610926/287948
    2. EXTENSION ltree, https://www.postgresql.org/docs/current/static/ltree.html
    3. WITH RECURSIVE, https://coderwall.com/p/whf3-a/hierarchical-data-in-postgres

* Adaptation context for a project: https://github.com/frictionlessdata/tableschema-php/issues/35

Tools for datapacks:
* Forms from samples: ...?? where?
* CSV validation of datapack: https://github.com/frictionlessdata/goodtables-py
* Online visualization: 
* Pandas reader: https://github.com/rgieseke/pandas-datapackage-reader

Tools for help sql-unifier:
* An API to expose by SQL: http://docs.datahub.io/developers/api/ 
* ...

----
## Using connection strings
See [postgresql connect strings](https://www.postgresql.org/docs/current/static/libpq-connect.html).

## Problems using csvsql

Shell example of use [csvkit power tools](http://csvkit.readthedocs.io/en/1.0.2/tutorial/3_power_tools.html):

```sh
csvsql --db \
  "postgresql://xxx@yyyPostgresqldbserver:pasWord@aaa-postgresqldbserver.postgres.database.azure.com:5432/myDatabase" \
  --insert RELATORIO_DTB_BRASIL_MUNICIPIO.csv

...
```

Problems using `csvsql`:
* foregin table in customized inserts: do the inserts by standard SQL, not by tool.  So, no option to the big-json table.
* syntax of names: no option to "no quotes syntax"
* performance1, of remote insert: ideal is to get CSV datasets in the server, or transfer the isert scripts... So need option to generate SQL script. See [csvsql --insert](http://csvkit.readthedocs.io/en/1.0.2/scripts/csvsql.html), "Only valid when --db is specified".
* performance2: compare usual local insert (10 or more columns table) with insert of rows with JSONb arrays.
* performance3: chunks of values in some inserts is better tham many inserts.

## Compare disk usage
By Linux's `df` and PostgreSQL functions. See: 
* https://www.postgresql.org/docs/current/static/disk-usage.html
* `man df` about 1k block usage or [question](https://askubuntu.com/q/977096/439867) and pg question... https://stackoverflow.com/q/47334174/287948 

----
## WHAT and WHY ... Expanding (draft)

***WHAT***

* Transform *standard datasets* into standard SQL tables.

* Esasy to build new datasets as a mix-dataset from standard ones, knowing or modeling relationships (SQL JOINS, etc.).

* Offer  "standard SQL VIEWs" (table names and column names), for dataset SQL-representation and for  standardized  mix-dataset (natural JOINS).

* Offer a simple universal *data-transformation language* (SQL!) to describe, in a  standard and [reproductible way](https://en.wikipedia.org/wiki/Reproducibility), the [data provenance](https://en.wikipedia.org/wiki/Data_lineage) of my datasets (and perhaps any standard dataset).

* See standard [Datasets](https://github.com/datasets) and [Datasets-BR](https://github.com/datasets-br) as an "ecossystem of reliable data" that have long-term  [digital preservation](https://en.wikipedia.org/wiki/Digital_preservation)  at *git* repositories, and an enhanced access by standard [class modeling](https://en.wikipedia.org/wiki/Class_diagram), standard  API interfaces (as GraphQL with [PostGraphQL](https://github.com/postgraphql/postgraphql)), or consuming it as standard SQL tables.

* ...

***WHY***

* To be portable: all datasets in one table.

* To be easy for me: I like SQL, and there are costs of test and learning to use other (non-standard) tools like CSVkit.

* To be easy to produce new mix-datasets, in a realiable and standaerd way.

* To be easy to use the Datasets in PostgreSQL databases, as an independent, refreshable and flexible SQL-SCHEMA.

* To be easy to offer the Datasets for my users, in standard APIs.

* ...


-----


----

## ... Expanding (draft)

Perhaps a WHAT/WHY list offer good clues about the ideia and its context...  But a *wish list* or a "real life near-to-implement list"?  Below a first draft of what I am implementing as proof of concept.

***WHAT***

* Transfer *standard Datasets* to PostgreSQL database, transforming it into to fast, reliable and compact data-representations (CSV lines as JSONb arrays).

* Offer  "standard SQL VIEWs" (standard *table names* and *column names*) for the dataset SQL-representation.<br/>PS: so also offer a simple universal *data-transformation language* (SQL) to describe, in a  standard and [reproductible way](https://en.wikipedia.org/wiki/Reproducibility), the [data provenance](https://en.wikipedia.org/wiki/Data_lineage) of my datasets (and perhaps any standard dataset).

* Do [class modeling](https://en.wikipedia.org/wiki/Class_diagram) of all datasets. (illustred below from   [sql-unifier/src/Appendix](https://github.com/datasets-br/sql-unifier/tree/master/src#appendix).). 

* Build (easy to) new datasets, as a mixed-datasets, from standard ones, knowing or modeling relationships (SQL JOINS, etc.). See illustration bellow.

* See standard [Datasets](https://github.com/datasets) and [Datasets-BR](https://github.com/datasets-br) as an "ecossystem of reliable data" that have long-term  [digital preservation](https://en.wikipedia.org/wiki/Digital_preservation)  at *git* repositories, and an enhanced access by standard [class modeling](https://en.wikipedia.org/wiki/Class_diagram), standard  API interfaces (as GraphQL with [PostGraphQL](https://github.com/postgraphql/postgraphql)), or consuming it as standard SQL tables.

* ...

***WHY***

* To be portable: all datasets in one table.

* To be easy for me: I like SQL, and there are costs of test and learning to use other (non-standard) tools like CSVkit.

* To be easy to produce new mix-datasets, in a realiable and standaerd way.

* To be easy to use the Datasets in PostgreSQL databases, as an independent, refreshable and flexible SQL-SCHEMA.

* To be easy to offer the Datasets for my users, in standard APIs.

* ...


-----
Links

![](https://camo.githubusercontent.com/38c18e4e29b1875125ba9fdeca1f47f700719309/68747470733a2f2f79756d6c2e6d652f37626138663135662e706e67)

See datasets as diagrams:
[ ![](https://yuml.me/8fbb7469.png) ](https://github.com/datasets-br/sql-unifier/tree/master/src#see-datasets-as-diagrams)

------

## Base36, as general use in LexML or here?

```sql
/**
 * Base36 integer conversion.
 * @see https://gist.github.com/btbytes/7159902
 */
CREATE or replace FUNCTION base36_encode(IN digits bigint, IN min_width int = 0) RETURNS varchar AS $$
DECLARE
    chars char[]; 
    ret varchar; 
    val bigint; 
BEGIN
    chars := array['0','1','2','3','4','5','6','7','8','9',
      'a','b','c','d','e','f','g','h','i','j','k','l','m','n','o','p','q','r','s','t','u','v','w','x','y','z'  
    ];
    val := digits; 
    ret := ''; 
    IF val < 0 THEN 
        val := val * -1; 
    END IF; 
    WHILE val != 0 LOOP 
        ret := chars[(val % 36)+1] || ret; 
        val := val / 36; 
    END LOOP;

    IF min_width > 0 AND char_length(ret) < min_width THEN 
        ret := lpad(ret, min_width, '0'); 
    END IF;

    RETURN ret;
END;
$$ LANGUAGE plpgsql IMMUTABLE;

CREATE or replace FUNCTION lib.br_city_id_gap(text) RETURNS int AS $f$
-- Gap maximo de 10 conforme convenção códigos IBGE. Avaliação de balanço inspirada pela raiz quadrada:
-- SELECT json_build_object(i,s) from (select substr(unaccent(name),1,1) as i, count(*) as n, sqrt(count(*))::int as s 
--    from tmpcsv_cities_wiki group by 1 order by 2 desc) t;

	SELECT CASE WHEN jgap->ini IS NULL THEN 3 ELSE (jgap->>ini)::int END 
	FROM  
	(SELECT upper(substr(unaccent($1),1,1)) as ini) t1,
	(SELECT '{"S":10,"C":10,"P":9,"A":8,"M":8,"I":8,"B":8,"T":6,"J":6,"R":6,"N":6,"G":6,"L":6,"F":4,"V":4,"D":4,"E":4,"O":4,"U":4}'::JSON as jgap) t2;
$f$ LANGUAGE SQL IMMUTABLE;

```