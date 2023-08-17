Welcome to the SS23_ADSP_TCF wiki! 

Here you can find all the necessary information about the structure of our TCF Project. 

For setup and deployment be sure to read the [README](https://github.com/Corgam/SS23_ADSP_TCF#ss23_adsp_tcf) file. To see the documentation of all the endpoints, deploy the project, and visit `localhost:8080/docs` to see the Swagger docs.

### Frontend

The description and the structure of our Frontend can be found [here](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Frontend-Structure). 

### Backend

The description and the structure of our Backend can be found [here](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend-Structure). Moreover, the documentation of specific JSON Objects can be read here:

* [Journey Object](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Journey-Objects)
* [Datafile Object](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Datafile-Objects)
  * [Referenced Datafile](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Datafile-Objects#referenced) - supports additional media or data files 
  * [Not Referenced Datafile](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Datafile-Objects#not-referenced) - supports JSON objects type data only
* [Filter Objects](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects)
  * [Simple Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#simple-filters) - atomic filters containing only single operation
    * [String Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#string-operations) - CONTAINS, MATCHES
    * [Geo-data Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#geo-data-operations) - RADIUS, AREA
    * [Boolean Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#boolean-operations) - IS
    * [Number Operations](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#number-operations) - EQ, GT, GTE, LT, LTE
  * [Boolean Concatenation Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#boolean-concatenation-filters) - filters supporting boolean concatenation
    * [AND Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#and-filters) - boolean AND
    * [OR Filters](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects#or-filters) - boolean OR