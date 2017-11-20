
1. Check if you using PostgreSQL v9.5+ with the SQL command `SELECT version()`.
 
2. If there are no special database, create *trydatasets* database. <br/>Supposing here (*demos* and tutorians)  the `psql  postgresql://postgres:postgres@localhost/trydatasets` terminal command. 

3. `git clone https://github.com/datasets-br/try-sql-datasets.git; cd try-sql-datasets`. <br/>Supposing here that you are using the default `conf.json` file, with no edition... But you can edit with no problem, after understanded basic.

4. `php src/php/pack2sql.php`, that generates a cache-folder from default `conf.json`, so after run with no error, you have a `src/cache/make.sh` file.

5.  run `sh src/cache/make.sh`

6. Check if the summary is like the showed 

For other informations, see [src/README.md](https://github.com/datasets-br/sql-unifier/tree/master/src/README.md).

Next: edit `conf.json` reading [[How to config and import datasets]], or do changes reading [[How to use SQL commands]]. 