In order to use the Filter Route `/api/datafiles/filter`, a filterSet JSON object needs to be provided in the body of HTTP request.


Indifferent from the number and type of filters, they all need to be inside the `filterSet` array. Both [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter) and [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Boolean-concatenation) are supported.

```
{
  "filterSet": [
    filter, booleanFilter, filter2
  ]
}
```

<details>
  <summary>JSON Example: filterSet </summary>


</details>

### Filter Types

* [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter) - atomic filters containing only single operation
  * [String Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter#string-operations) - CONTAINS, MATCHES
  * [Geo-data Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter#geo-data-operations) - RADIUS, AREA
  * [Number Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter#number-operations)
  * [Boolean Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Simple-filter#boolean-operations)
* [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Boolean-concatenation) - filters supporting boolean concatenation
  * [AND Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Boolean-concatenation#and-filters)
  * [OR Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Boolean-concatenation#or-filters)