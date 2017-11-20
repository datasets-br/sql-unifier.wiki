You can import to `dataset.big` table any dataset prepared with a [standard `datapackage.json` v1.0](http://frictionlessdata.io/specs/data-package/), at many places:

* at Github.com
* at your machine (Localhost) 

and, when your local CSV files have no *datapackage* descriptor.  

## The `conf.json` file
With distribution, and at [[Example 1]], we have,

```json
  "db": "postgresql://postgres:postgres@localhost:5432/trydatasets",
  "github.com":{
    "lexml/lexml-vocabulary":null,
    "datasets/language-codes":null,
    "datasets/country-codes":null,
    "datasets/world-cities":{
      "_corrections_":{"resources":[{"primaryKey": "geonameid"}]}
    },
    "datasets-br/state-codes":"br-state-codes",
    "datasets-br/city-codes":null
  },
  "useBig":true,  "useIDX":false,        "useRename":true,
  "useYUml":true, "useAllNsAsDft":false
}
```

* *db* is the [PostgreSQL connection string](https://www.postgresql.org/docs/9.6/static/libpq-connect.html#LIBPQ-CONNSTRING).

* *github.com* is a well-knowned place for datasets... So, only with Github's project name the software can get all files. Contents and some explanations:

    - `"datasets/language-codes":null` is a Github project at http://github.com/datasets/language-codes <br/> There are a [/datapackage.json](https://github.com/datasets/language-codes/blob/master/datapackage.json) file and a [/data](https://github.com/datasets/language-codes/tree/master/data) folder with the CSV files pointed by `datapackage.json`. There are 4 CVS files, the `null` say that you need all of them.

    - `"datasets-br/state-codes":"br-state-codes"`, here the string "br-state-codes" reduced "all" to only one CSV. It is at [datasets-br/state-codes/data](https://github.com/datasets-br/state-codes/tree/master/data).

    - `"datasets/world-cities":{...}` is also not null, but now have some information. The typical one is to do correctins, and it is only a replacement for other informations at the project's [datapackage.json](https://github.com/datasets/world-cities/blob/master/datapackage.json). The first item at "resources" array.

* *useBig*, *useIDX*, etc. are flags.

### Using local and local-csv

Other conf.json example:

```json
{
   "db":"postgresql://postgres:postgres@localhost:5432/trydatasets",
   "github.com":{
        "datasets/country-codes":null,
        "datasets-br/state-codes":"br-state-codes",
        "datasets-br/city-codes":null
   },
   "local": {
        "/tmp/test1":null
   },
   "local-csv":{
     "test2017":{
       "separator":";",
       "folder":"/home/user/mytests"
     },
     "otherTests":"/home/user/myOthertests"
   },
   "useBig":true, "useIDX":false, "useRename":true
}
```

* `"local"` lists the local folders containing usual `datapackage.json` at root, so all other behaviours are the same tham Github's. 

* `"local-csv"` poits directly a CSV files, with no *datapackage* descriptor. So, some more information is necessary. Most commom is the CSV-separator. The name is used to define dataset's namespace.

## Associated importation

The configuration and first output results are at [[Example 1]].  

...