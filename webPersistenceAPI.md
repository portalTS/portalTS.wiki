# Persistence Module API (Web Service - RESTful)

In this documents the RESTful API exposed by the API Module are described.

## Responses
All response are structured as follows:
```json
{
  "result": "OK",
  "data": ...
}
```

To check if the request was successfully executed, it is necessary to verify that the `result` property is `OK`.
A `result` different to `OK` means that something goes wrong. In that case, it is possible to check if an `error` property is present and inspect its value (normally it should be a string containing a readable message).


## Collections list

This method returns all the available collections

Method:
```
GET /api/collections
```

Response:
```json
{
    "result": "OK",
    "data": [
        {
            "_id": "56030ff334bbd0a2e2140196",
            "name": "pmodules__persistence__test",
            "created_by": "55f15d09597799b6712fd2fd",
            "created_at": "2015-09-23T20:47:47.633Z",
            "__v": 0
        }
    ]
}
```

## Create a new collection

This method creates a new collection with the specified name. It can be executed only by administrators.

Method:
```
POST /api/collections
```
Body:
```json
{
    "name": "collectionName"
}
```
Response:
```json
{
  "result": "OK",
  "data": {
    "__v": 0,
    "name": "pmodules__persistence__collectionName",
    "created_by": "56bccdd92b16bb8b7c130724",
    "created_at": "2016-06-22T13:40:07.453Z",
    "_id": "576a953703e73706005b1080"
  }
}
```

## Delete a collection

This method deletes a collection with the specified name (and all of its documents). It can be executed only by administrators.

Method:
```
DELETE /api/collections/{collectionName}
```
Response:
```json
{
  "result": "OK",
  "data": true
}
```




## Create a new document
This method creates a new document inside a collection.
The document can be any JSON object.

Method:
```
POST /api/documents/{collectionName}
```
Body:
```json
{
    "value": "string",
    "array": [
        {
            "a": 1,
            "b": 2
        }
    ],
    "size": 999
}
```
Response:
```json
{
  "result": "OK",
  "data": {
    "__v": 0,
    "_updated_at": "2016-06-22T13:57:22.294Z",
    "_created_at": "2016-06-22T13:57:22.294Z",
    "_collection": "576a953703e73706005b1080",
    "_author": "56bccdd92b16bb8b7c130724",
    "_public_readable": false,
    "_public_writable": false,
    "_payload": {
      "size": 999,
      "array": [
        {
          "b": 2,
          "a": 1
        }
      ],
      "value": "string"
    },
    "_id": "576a994203e73706005b1081",
    "_updates": [],
    "_writable": [],
    "_readable": []
  }
}
```

Note: the original document is specified inside the `_payload` property. The other values contains metadata, like the creation time, the author and so on. The `_public_readable`, `_public_writable`, `_readable` and `_writable` properties specify the access policy of the document. By default, the document is readable and writable only by the author.

## Retrieve a single document
This method returns the document specified by its id.

Method:
```
GET /api/documents/{collectionName}/{documentId}
```
Response:
```json
{
  "result": "OK",
  "data": {
    "_id": "576a994203e73706005b1081",
    "_updated_at": "2016-06-22T14:09:27.066Z",
    "_created_at": "2016-06-22T13:57:22.294Z",
    "_collection": "576a953703e73706005b1080",
    "_author": "56bccdd92b16bb8b7c130724",
    "_public_readable": true,
    "_public_writable": false,
    "_payload": {
      "value": "string",
      "array": [
        {
          "a": 2,
          "b": 3
        }
      ],
      "size": 1000
    },
    "__v": 2,
    "_updates": [
      {
        "by": "56bccdd92b16bb8b7c130724",
        "at": "2016-06-22T14:03:57.389Z",
        "_id": "576a9acd03e73706005b1082"
      },
      {
        "by": "56bccdd92b16bb8b7c130724",
        "at": "2016-06-22T14:09:27.062Z",
        "_id": "576a9c1703e73706005b1083"
      }
    ],
    "_writable": [
      "576a8be303e73706005b107f"
    ],
    "_readable": []
  }
}
```

## Delete a document
This method deletes the document specified by its id.

Method:
```
DELETE /api/documents/{collectionName}/{documentId}
```
Response:
```
{
  "result": "OK",
  "data": true
}
```

## Update a document
This method updates the value of the document. It is possible to directly modify only the `_payload` property of a retrieved document.

Method:
```
PUT /api/documents/{collectionName}/{documentId}
```
Body:
```json
{
    "value": "string",
    "array": [
        {
            "a": 2,
            "b": 3
        }
    ],
    "size": 1000
}
```
Response:
```json
{
  "result": "OK",
  "data": {
    "_id": "576a994203e73706005b1081",
    "_updated_at": "2016-06-22T14:03:57.391Z",
    "_created_at": "2016-06-22T13:57:22.294Z",
    "_collection": "576a953703e73706005b1080",
    "_author": "56bccdd92b16bb8b7c130724",
    "_public_readable": false,
    "_public_writable": false,
    "_payload": {
      "size": 1000,
      "array": [
        {
          "b": 3,
          "a": 2
        }
      ],
      "value": "string"
    },
    "__v": 1,
    "_updates": [
      {
        "by": "56bccdd92b16bb8b7c130724",
        "at": "2016-06-22T14:03:57.389Z",
        "_id": "576a9acd03e73706005b1082"
      }
    ],
    "_writable": [],
    "_readable": []
  }
}
```


Warning: remember to put inside the request body only the `_payload` property of a retrieved document.

## Modify the access policy of a document
This method modifies the access policy of the selected document.
In the request body, it is necessary to specify the following properties:
* `public_writable`, `true` if the document should be public updatable, `false` otherwise;
* `public_readable`, `true` if the document should be public readable, `false` otherwise;
* `writable`, an array containing the id of each groups that can update the document;
* `readable`, an array containing the id of each groups that can read the document.

Method:
```
PUT /api/documents/{collectionName}/{documentId}
```
Body:
```json
{
    "public_writable": false,
    "public_readable": true,
    "writable": ["576a8be303e73706005b107f"],
    "readable": []
}
```
Response:
```json
{
  "result": "OK",
  "data": {
    "_id": "576a994203e73706005b1081",
    "_updated_at": "2016-06-22T14:09:27.066Z",
    "_created_at": "2016-06-22T13:57:22.294Z",
    "_collection": "576a953703e73706005b1080",
    "_author": "56bccdd92b16bb8b7c130724",
    "_public_readable": true,
    "_public_writable": false,
    "_payload": {
      "value": "string",
      "array": [
        {
          "a": 2,
          "b": 3
        }
      ],
      "size": 1000
    },
    "__v": 2,
    "_updates": [
      {
        "by": "56bccdd92b16bb8b7c130724",
        "at": "2016-06-22T14:03:57.389Z",
        "_id": "576a9acd03e73706005b1082"
      },
      {
        "by": "56bccdd92b16bb8b7c130724",
        "at": "2016-06-22T14:09:27.062Z",
        "_id": "576a9c1703e73706005b1083"
      }
    ],
    "_writable": [
      "576a8be303e73706005b107f"
    ],
    "_readable": []
  }
}
```

## Retrieve documents of a collection

This method retrieves the documents inside a collection. It is possible to specify:
* *where*, in order to retrieve only a subset of documents satisfying the criteria set;
* *fields*, in order to limit the fields of the returned documents;
* *limit*, the maximum number of documents to retrieve;
* *offset*, the number of documents, starting from the first, to ignore

NOTE: the *where* parameter must be a valid MongoDB selection object. Moreover, the *where* rules are used directly in the `_payload` of the document, with the exception of `_author`, `_created_at` and `_updated_at` fields.


Method:
```
GET /api/documents/{collectionName}
```
Optional parameters (as query parameters):
* where=ENCODED_JSON_OBJECT
* fields='field1,field2'
* limit=10
* offset=5
Response:
```json
{
  "result": "OK",
  "data": [
    {
      "_id": "576a994203e73706005b1081",
      "_updated_at": "2016-06-22T14:09:27.066Z",
      "_created_at": "2016-06-22T13:57:22.294Z",
      "_collection": "576a953703e73706005b1080",
      "_author": "56bccdd92b16bb8b7c130724",
      "_public_readable": true,
      "_public_writable": false,
      "_payload": {
        "value": "string",
        "array": [
          {
            "a": 2,
            "b": 3
          }
        ],
        "size": 1000
      },
      "__v": 2,
      "_updates": [
        {
          "by": "56bccdd92b16bb8b7c130724",
          "at": "2016-06-22T14:03:57.389Z",
          "_id": "576a9acd03e73706005b1082"
        },
        {
          "by": "56bccdd92b16bb8b7c130724",
          "at": "2016-06-22T14:09:27.062Z",
          "_id": "576a9c1703e73706005b1083"
        }
      ],
      "_writable": [
        "576a8be303e73706005b107f"
      ],
      "_readable": []
    }
  ]
}
```
