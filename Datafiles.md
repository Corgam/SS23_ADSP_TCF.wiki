Examples of Datafile JSON objects supported by our backend for GET, POST, PUT and DELETE operations.

### Referenced
This data contains a URL to the resource: some media (picture, video, or sound file) or a data file of any format:
```
title: string,
description: string,
dataType: REFERENCED,
tags: [string1, string2, ...],
content: 
  url: string,
  mediaType: PHOTO | VIDEO | SOUNDFILE,
  location:
    type: "Point",
    coordinates: [longitude, latitude]
```
<details>
  <summary>JSON Example</summary>

```json
{
  "title": "SomeData",
  "description": "Here is some nice description",
  "dataType": "REFERENCED",
  "tags": [
    "test","pic"
  ],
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
</details>

### Not Referenced
This data contains data in the form of JSON Object or string:
```
title: string,
description: string,
dataType: NOTREFERENCED,
tags: [string1, string2, ...],
content: 
  data:
    jsonObject
  location:
    type: "Point",
    coordinates: [longitude, latitude]
```
<details>
  <summary>JSON Example</summary>

```json
{
  "title": "SomeData",
  "description": "Here is some nice description",
  "dataType": "NOTREFERENCED",
  "tags": [
    "test", "pic"
  ],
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

</details>