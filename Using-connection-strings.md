
Shell examples of use [csvkit power tools](http://csvkit.readthedocs.io/en/1.0.2/tutorial/3_power_tools.html)  with [postgresql connect strings](https://www.postgresql.org/docs/current/static/libpq-connect.html):

```sh
csvsql --db \
  "postgresql://xxx@yyyPostgresqldbserver:pasWord@aaa-postgresqldbserver.postgres.database.azure.com:5432/myDatabase" \
  --insert RELATORIO_DTB_BRASIL_MUNICIPIO.csv

...
```

