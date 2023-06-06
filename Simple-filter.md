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
            "center": {
              "coordinates": [45,45],
              "type": "Point"
            },
            "radius": 10
          },
          "negate": false
        }
      ]
    }
    ```

- **AREA** - Returns all geo-data in a specified area (polygon)

    <details>
      <summary>Example: AREA Filter </summary>
    </details>

### Numbers operations

### Boolean operations