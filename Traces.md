Traces are JSON objects supported by our backend, which can be seen as a single node in the exploration journey of a user.

Each of the traces contains the following fields:
```
title*: string,
description: string,
tags*: [string1, string2, ...],
author*: string,
parent: ID of the MongoDB's document of the parent Trace
visibility*: PUBLIC | PRIVATE
filterSet: Simple or Boolean Concatenation filters
```
with `*` keys required, and more info about `filterSet` found [here](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Filters).

JSON Example

```json
{
  "title": "string",
  "description": "string",
  "tags": [
    "string"
  ],
  "filterSet": [
    {
      "key": "tags",
      "operation": "CONTAINS",
      "value": "new",
      "negate": false,
    }
  ],
  "author": "string",
  "parent": "646365496740ded7a396f5d0",
  "visibility": "PUBLIC"
}

```