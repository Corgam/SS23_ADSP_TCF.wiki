Datafile objects are the atomic documents supported by our backend database. They contain individual metadata as well as the actual data for a single data object. 

Note: MongoDB appends multiple attributes to newly created documents, including the documents' IDs. Therefore, these are not described below and can be seen when receiving the documents or by reading [MongoDB's documentation](https://www.mongodb.com/docs/manual/core/document/).

### Referenced
This data contains a URL to the resource: some media (picture, video, or sound file) or a data file of any format:
```
title*: string,
description: string,
dataType*: REFERENCED,
tags*: [string1, string2, ...],
dataSet*: string (one of the supported datasets or NONE)
uploadID: ID created on dataset file upload. All datafiles with the same uploadID were created from a single file.
content*: 
  url*: string,
  mediaType*: PHOTO | VIDEO | SOUNDFILE,
  location*:
    type*: "Point",
    coordinates*: [longitude, latitude]
```
with `*` keys required. 

JSON Example

```json
{
  "title": "SomeData",
  "description": "Here is some nice description",
  "dataType": "REFERENCED",
  "tags": [
    "test","pic"
  ],
  "dataSet": "NONE",
  "content": {
    "url": "someURLstring",
    "mediaType": "PHOTO",
    "location": {
      "type": "Point",
      "coordinates": [
        45,45
      ]
    }
  }
}
```

### Not Referenced
This data contains data in the form of JSON Object or string:
```
title*: string,
description: string,
dataType*: NOTREFERENCED,
tags*: [string1, string2, ...],
dataSet*: string (one of the supported datasets or NONE)
uploadID: ID created on dataset file upload. All datafiles with the same uploadID were created from a single file.
content*: 
  data*:
    jsonObject
  location:
    type: "Point",
    coordinates: [longitude, latitude]
```
with `*` keys required. 


JSON Example

```json
{
  "title": "SomeData",
  "description": "Here is some nice description",
  "dataType": "NOTREFERENCED",
  "tags": [
    "test", "pic"
  ],
  "dataSet": "NONE",
  "content": {
    "data": {
      "data1": "Some data",
      "data2": "Better data"
    },
    "location": {
      "type": "Point",
      "coordinates": [
        45,45
      ]
    }
  }
}
```