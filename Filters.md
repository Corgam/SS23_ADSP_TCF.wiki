Examples of Filter JSON objects supported by our backend for filter route.

Indifferent from the amount of filters, they need to be provided inside a JSON object with `filterSet` array:

```
{
  "filterSet": [
    filter, booleanFilter, filter2
  ]
}
```

Both simple and boolean filters are supported.

<details>
  <summary>Example: filterSet </summary>


</details>

## Simple filter
In order to use a simple filter, a JSON object with the following key-value pairs needs to be provided:
```
key: string
operation: <see supported operations>
value: <based on operation>
negate: boolean
```
where, `key` is a path to the variable, `operation` is the desired operation, `value` changes based on different operations and `negate` works like NOT boolean operation on the whole filter.

<details>
  <summary>Example: Basic filter </summary>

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
</details>

### String operations
- **CONTAINS** - returns data containing the specified value

    <details>
      <summary>Example: CONTAINS Filter </summary>
    </details>

- **MATCHES** - returns data the same as the specified value

    <details>
      <summary>Example: MATCHES Filter </summary>
    </details>

### Geo-data operations
- **RADIUS** - returns all geo-data in the radius of `r` of a specific point.

    <details>
      <summary>Example: RADIUS Filter </summary>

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


    </details>

- **AREA** - Returns all geo-data in a specified area (polygon)

    <details>
      <summary>Example: AREA Filter </summary>
    </details>

## Boolean concatenation

In order to use a boolean filter, a JSON object with the following key-value pairs needs to be provided:

<details>
  <summary>Example: AND filter </summary>


</details>
<details>
  <summary>Example: OR filter </summary>


</details>