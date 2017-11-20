You can import to `dataset.big` table any dataset prepared with a [standard `datapackage.json` v1.0](http://frictionlessdata.io/specs/data-package/), at many places:

* at Github.com
* at your machine (Localhost) 

and, when your local CSV files have no *datapackage* descriptor.  

```json
{
   "db":"postgresql://postgres:postgres@localhost:5432/trydatasets",
   "github.com":{
        "datasets/country-codes":null,
        "datasets-br/state-codes":"br-state-codes",
        "datasets-br/city-codes":null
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