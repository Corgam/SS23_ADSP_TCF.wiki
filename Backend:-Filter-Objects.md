In order to use the Filter Route `/api/datafiles/filter`, a filterSet JSON object needs to be provided in the body of HTTP request.


Indifferent from the number and type of filters, they all need to be inside the `filterSet` array. Both [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#simple-filters) and [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#boolean-concatenation-filters) are supported.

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

* [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#simple-filters) - atomic filters containing only single operation
  * [String Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#string-operations) - CONTAINS, MATCHES
  * [Geo-data Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#geo-data-operations) - RADIUS, AREA
  * [Boolean Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#boolean-operations) - IS
  * [Number Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#number-operations) - EQ, GT, GTE, LT, LTE
* [Boolean Concatenation Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#boolean-concatenation-filters) - filters supporting boolean concatenation
  * [AND Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#and-filters) - boolean AND
  * [OR Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#or-filters) - boolean OR

# Simple Filters

In order to use a simple filter, a JSON object with the following key-value pairs needs to be provided:
```
key: string
operation: <see supported operations>
value: <based on operation>
negate: boolean
```
where, `key` is a path to the variable, `operation` is the desired operation, `value` changes based on different operations and `negate` works like NOT boolean operation on the whole filter.

### String operations
- **CONTAINS** - returns data containing the specified value (regex search)

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"CONTAINS",
          "value": "pic",
          "negate": false
        }
      ]
    }
    ```

- **MATCHES** - returns data with value the same as the specified value

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"MATCHES",
          "value": "test",
          "negate": false
        }
      ]
    }
    ```
### Geo-data operations
- **RADIUS** - returns all geo-data in the radius of `r` of a specific point.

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
        }
      ]
    }
    ```

- **AREA** - Returns all geo-data in a specified area (Polygon). The first and the last coordinates need to be the same in order to close the loop.

    ```json
    {
      "filterSet": [
        {
          "key": "content.location",
          "operation": "AREA",
          "value": {
            "vertices": [
              [52.65215, 14.078649],
              [52.097911, 13.618036],
              [52.335128, 12.590001],
              [52.896474, 13.110694],
              [52.65215, 14.078649]
            ],
          },
          "negate": false,
        }
      ]
    }
    ```

### Boolean operations

- **IS** - Returns all documents with the key **equal** to the provided boolean value.

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"IS",
          "value": true,
          "negate": false
        }
      ]
    }
    ```

### Number operations

- **EQ** - Returns all documents with the key **equal** to the provided numerical value.

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"EQ",
          "value": 10,
          "negate": false
        }
      ]
    }
    ```

- **GT** - Returns all documents with the key **greater than** the provided numerical value. 

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"GT",
          "value": 50,
          "negate": false
        }
      ]
    }
    ```

- **GTE** - Returns all documents with the key **greater than or equal** to the provided numerical value. 

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"GTE",
          "value": 35,
          "negate": false
        }
      ]
    }
    ```

- **LT** - Returns all documents with the key **less than** the provided numerical value. 

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"LT",
          "value": 4,
          "negate": false
        }
      ]
    }
    ```

- **LTE** - Returns all documents with the key **less than or equal** to the provided numerical value. 

    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"LTE",
          "value": 33,
          "negate": false
        }
      ]
    }
    ```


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
