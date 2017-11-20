## Summary
[JSON-schema](http://json-schema.org) types 

name|Description|about
----|--------|----
tab-aoa|JSON Tabular Array of Array-rows, one SQL field with all rows. Separated header. Best.|[ref](http://frictionlessdata.io/specs/tabular-data-resource/#json-tabular-data)
tab-1apr|Tabular, distributed in many SQL rows, one JSON-array per SQL-row.|[ref]()
objs-free|Objects, free-structure, all dataset in only one JSON set of objects. Non tabular (ex. free taxonomy)|
json-ld| JSON for Linking Data, [W3C standard v1.0 of 2014](https://www.w3.org/TR/json-ld/) | [ref](https://json-ld.org)
tab-aoo|JSON Tabular Array of Object-rows, one SQL field with all rows. Please avoid! prefer tab-aoa.|[ref](http://frictionlessdata.io/specs/tabular-data-resource/#json-tabular-data)
tab-1opr|Tabular, distributed in many SQL rows, each row with an Object. Please avoid! prefer tab-1apr.|[ref]()
tab-aoa-trans1|A tab-aoa with Transactional-expenditure-data-v1 (see URL) semantics and its minimal structure.|[ref](http://frictionlessdata.io/specs/fiscal-data-package/#transactional-expenditure-data)

Other types, valid only for output

## Examples
All examples using near the same content.

### json-ld

### objs-free

### tab-1apr

### tab-1opr

### tab-aoa
```json
[
  [ "A", "B", "C" ],
  [ 1, 2, 3, "x" ],
  [ 4, 5, 6, "y" ]
]
```

### tab-aoa-trans1

### tab-aoo

