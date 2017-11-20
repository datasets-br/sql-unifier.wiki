
## Presention and rationale

...Some "what-and-why" items, explaining project's moivation... Or jump to [roadmap](#rodadmap-and-rationale).

### WHAT

* Transfer *standard Datasets* to a PostgreSQL database, transforming it into fast, reliable and compact data-representations (CSV lines as JSONb arrays).

* Offer  "standard SQL VIEWs" (standard *table names* and *column names*) for the dataset SQL-representation.<br/>PS: so also offer a simple universal *data-transformation language* (SQL) to describe, in a  standard and [reproductible way](https://en.wikipedia.org/wiki/Reproducibility), the [data provenance](https://en.wikipedia.org/wiki/Data_lineage) of my datasets (and perhaps any standard dataset).

* Do [class modeling](https://en.wikipedia.org/wiki/Class_diagram) of all datasets. (illustred below from   [sql-unifier/src/Appendix](https://github.com/datasets-br/sql-unifier/tree/master/src#appendix).). 

* Build (easy to) new datasets, as a mixed-datasets, from standard ones, knowing or modeling relationships (SQL JOINS, etc.). See illustration bellow.

* See standard [Datasets](https://github.com/datasets) and [Datasets-BR](https://github.com/datasets-br) as an "ecossystem of reliable data" that have long-term  [digital preservation](https://en.wikipedia.org/wiki/Digital_preservation)  at *git* repositories, and an enhanced access by standard [class modeling](https://en.wikipedia.org/wiki/Class_diagram), standard  API interfaces (as GraphQL with [PostGraphQL](https://github.com/postgraphql/postgraphql)), or consuming it as standard SQL tables.

* ...

### WHY

* To be portable: all datasets in one table.

* To be easy for me: I like SQL, and there are costs of test and learning to use other (non-standard) tools like CSVkit.

* To be easy to produce new mix-datasets, in a realiable and standaerd way.

* To be easy to use the Datasets in PostgreSQL databases, as an independent, refreshable and flexible SQL-SCHEMA.

* To be easy to offer the Datasets for my users, in standard APIs.

* ...

## Rodadmap and rationale

... next steps? ...

1. Consensus about a "SQL-kernel" framework to do all basic things.

2. Test with all 

2. Test with other people and import/expot/analyse tools as CSVkit or Goodtables.

3. Test with all datasets of http://github.com/datasets

3. API: consuming online the datasets by GraphQL's interface of [PostGraphQL project](https://github.com/postgraphql/postgraphql)... Or others like http://postgrest.com

4. Expand and finesh.




