Journeys are JSON objects supported by our backend, which can be seen as a single node in the data exploration of a user. 

In order to modify a Journey, it can be continued, thus creating a child of a given journey.

Each of the Journey contains the following fields:
```
title*: string,
description: string,
tags*: [string1, string2, ...],
author*: string,
parentID: ID of the MongoDB's document of the parent Journey
visibility*: PUBLIC | PRIVATE
collections: array of collections
  title: string
  filterSet: Simple or Boolean Concatenation filters
```
with `*` keys required, and more info about `filterSet` found [here](https://github.com/Corgam/SS23_ADSP_TCF/wiki/Backend:-Filter-Objects).

JSON Example

```json
{
  "title": "Some Journey",
  "description": "A new beginning!",
  "tags": [
    "new", "journey"
  ],
  "author": "Emil",
  "parentID": "646365496740ded7a396f5d0",
  "visibility": "PUBLIC",
  "collections": [
    {
      "title": "string",
      "filterSet": [
        {
          "key":"tags",
          "operation":"CONTAINS",
          "value": "pic",
          "negate": false
        }
      ]
    }
  ]
}

```