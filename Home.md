Welcome to the SS23_ADSP_TCF wiki! 

Here you can find all the necessary information about our TCF Project. Be sure to also read the `README` file.


To see the documentation of all the endpoints, deploy the project and go to `localhost:8080/docs` to see the Swagger docs.

### Backend - Objects documentation

* [Journey Object](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Journeys)
* [Datafile Object](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Datafiles)
  * [Referenced Datafile](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Datafiles#referenced) - supports additional media or data files 
  * [Not Referenced Datafile](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Datafiles#not-referenced) - supports JSON objects type data only
* [Filter Object](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters)
  * [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter) - atomic filters containing only single operation
    * [String Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#string-operations) - CONTAINS, MATCHES
    * [Geo-data Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#geo-data-operations) - RADIUS, AREA
    * [Boolean Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#boolean-operations) - IS
    * [Number Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Simple-Filter#number-operations) - EQ, GT, GTE, LT, LTE
  * [Boolean Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation) - filters supporting boolean concatenation
    * [AND Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation#and-filters) - boolean AND
    * [OR Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters:-Boolean-Concatenation#or-filters) - boolean OR