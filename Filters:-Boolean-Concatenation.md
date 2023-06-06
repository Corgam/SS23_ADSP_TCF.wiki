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