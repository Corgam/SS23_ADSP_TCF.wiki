Examples of Filter JSON objects supported by our backend for filter route.

Indifferent from the amount of filters, they need to be provided inside a JSON object with `filterSet` array:

```
{
  "filterSet": [
    filter, booleanFilter, filter2
  ]
}
```



### Simple filter
In order to use a simple folder a following JSON object needs to be sent:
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

### Boolean concatenation

<details>
  <summary>Example: AND filter </summary>


</details>
<details>
  <summary>Example: OR filter </summary>


</details>