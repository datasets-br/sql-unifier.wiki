
Shell examples of use [csvkit power tools](http://csvkit.readthedocs.io/en/1.0.2/tutorial/3_power_tools.html)  with [postgresql connect strings](https://www.postgresql.org/docs/current/static/libpq-connect.html):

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

 