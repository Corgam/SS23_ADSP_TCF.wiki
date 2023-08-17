In order to use the Filter Route `/api/datafiles/filter`, a filterSet JSON object needs to be provided in the body of HTTP request.


Indifferent from the number and type of filters, they all need to be inside the `filterSet` array. Both [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter) and [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Boolean-concatenation) are supported.

```
{
  "filterSet": [
    <Simple or Boolean Concatenation filters>
  ]
}
```

JSON Example of `filterSet`, with a Simple Filter and a Boolean Concatenation Filter:

```json
{
  "filterSet": [
    {
      "key":"content.location",
      "operation":"RADIUS",
      "value": {
        "center": [45,45],
        "radius": 10
      },
      "negate": false
    },
    {
      "booleanOperation": "AND",
      "filters": [
        {
          "key": "tags",
          "operation": "CONTAINS",
          "value": "pic",
          "negate": false,
        },
        {
          "key": "tags",
          "operation": "CONTAINS",
          "value": "new",
          "negate": false,
        },
      ],
    },
  ]
}
```

### Filter Types

* [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter) - atomic filters containing only single operation
  * [String Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#string-operations) - CONTAINS, MATCHES
  * [Geo-data Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#geo-data-operations) - RADIUS, AREA
  * [Boolean Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#boolean-operations) - IS
  * [Number Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#number-operations) - EQ, GT, GTE, LT, LTE
* [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation) - filters supporting boolean concatenation
  * [AND Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation#and-filters) - boolean AND
  * [OR Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation#or-filters) - boolean OR

# Simple Filters



# Boolean Concatenation Filters

In order to use a boolean filter, a JSON object with the following key-value pairs needs to be provided:

```
filterSet:
  booleanOperation: AND | OR
  filters: [<simpleFilters>]
```
where the `booleanOperation` is the desired boolean operation and the `filters` is an array of any number of Simple Filters to be concatenated.

### AND Filters

Concatenates with `AND` all provided simple filters inside the `filters` array.

```json
{
  "filterSet": [
    {
      "booleanOperation": "AND",
      "filters": [
        {
          "key": "tags",
          "operation": "CONTAINS",
          "value": "pic",
          "negate": false,
        },
        {
          "key": "tags",
          "operation": "CONTAINS",
          "value": "new",
          "negate": false,
        },
      ],
    },
  ],
}
```


### OR Filters

Concatenates with `OR` all provided simple filters inside the `filters` array.

```json
{
  "filterSet": [
    {
      "booleanOperation": "OR",
      "filters": [
        {
          "key": "tags",
          "operation": "CONTAINS",
          "value": "pic",
          "negate": false,
        },
        {
          "key": "tags",
          "operation": "MATCHES",
          "value": "new",
          "negate": false,
        },
      ],
    },
  ],
}
```
