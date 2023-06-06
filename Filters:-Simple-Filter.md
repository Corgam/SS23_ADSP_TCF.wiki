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
          "value": "pic"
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
          "value": "test"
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

### Number operations

- **EQ** - Returns all documents with the key equal to the provided value.
- **EQ** - Returns all documents with the key equal to the provided value. 


    ```json
    {
      "filterSet": [
        {
          "key":"tags",
          "operation":"CONTAINS",
          "value": "pic"
          "negate": false
        }
      ]
    }
    ```

### Boolean operations