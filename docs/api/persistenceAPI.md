<a name="module_persistenceAPI"></a>

## persistenceAPI
API for the persistence layer module. This API is intended to be used internally by other server-side modules.


* [persistenceAPI](#module_persistenceAPI)
    * [~getCollections(callback)](#module_persistenceAPI..getCollections)
    * [~createCollection(name, _user, callback)](#module_persistenceAPI..createCollection)
    * [~deleteCollection(name, callback)](#module_persistenceAPI..deleteCollection)
    * [~searchDocuments(collectionName, where, fields, pagination, _user, callback)](#module_persistenceAPI..searchDocuments)
    * [~getDocument(collectionName, document_id, _user, callback)](#module_persistenceAPI..getDocument)
    * [~createDocument(collectionName, doc, _user, callback)](#module_persistenceAPI..createDocument)
    * [~updateDocument(collectionName, document_id, doc:any, _user, callback)](#module_persistenceAPI..updateDocument)
    * [~deleteDocument(collectionName, document_id, _user, callback)](#module_persistenceAPI..deleteDocument)
    * [~setDocumentPermission(collectionName, document_id, readable, publicReadable, writable, publicWritable, _user, callback)](#module_persistenceAPI..setDocumentPermission)
    * [~collectionsCallback](#module_persistenceAPI..collectionsCallback) : <code>function</code>
    * [~collectionCallback](#module_persistenceAPI..collectionCallback) : <code>function</code>
    * [~errorCallback](#module_persistenceAPI..errorCallback) : <code>function</code>
    * [~documentsCallback](#module_persistenceAPI..documentsCallback) : <code>function</code>
    * [~documentCallback](#module_persistenceAPI..documentCallback) : <code>function</code>

<a name="module_persistenceAPI..getCollections"></a>

### persistenceAPI~getCollections(callback)
getCollections - returns the list of available collections.

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>collectionsCallback</code> | standard callback function, with parameters err (if any) and the array of available collections |

<a name="module_persistenceAPI..createCollection"></a>

### persistenceAPI~createCollection(name, _user, callback)
createCollection - create a new collection with the specified name. It is necessary to specify the user that perform the action.

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the new collection |
| _user | <code>user.User</code> | the user that creates the collection |
| callback | <code>collectionCallback</code> | standard callback function, with the parameters err (if any) and the new collection. |

<a name="module_persistenceAPI..deleteCollection"></a>

### persistenceAPI~deleteCollection(name, callback)
deleteCollection - delete the collection with the specified name

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the collection to delete |
| callback | <code>errorCallback</code> | standard callback function, with the parameters err (if any) |

<a name="module_persistenceAPI..searchDocuments"></a>

### persistenceAPI~searchDocuments(collectionName, where, fields, pagination, _user, callback)
searchDocuments - Retrieve documents of the specified collection

It is possible to specify:

1. a where clause, in order to filter the results and to return only the needed documents;
2. the fields to retrieve, performing a projection;
3. a pagination creteria, in order to retrieve only a part of the results.


Example of a pagination object:

```javascript
{
    limit: 20,
    offset: 0
}
```

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the collection name |
| where | <code>any</code> | the where clause to select documents, following mongodb conventions |
| fields | <code>string</code> | A list of fields to return, separated by comma (null or empty means get everything) |
| pagination | <code>any</code> | An object containing two property: limit, indicating the maximum number of elements to return and offset, indicating the number of elements to skip starting from the first. If null, all documents will be returned |
| pagination.limit | <code>Number</code> | maximum number of elements to return |
| pagination.offser | <code>Number</code> | number of elements to skip starting from the first |
| _user | <code>user.User</code> | the user that perform the operation |
| callback | <code>documentsCallback</code> | standard callback function, with the err argument (if any) and retrieving the array of Document |

<a name="module_persistenceAPI..getDocument"></a>

### persistenceAPI~getDocument(collectionName, document_id, _user, callback)
getDocument - Retrieve the selected document of the selected collection

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to retrieve |
| _user | <code>user.User</code> | the user performing the operation |
| callback | <code>documentCallback</code> | standard callback function, with err argument (if any) and the retrieved document. |

<a name="module_persistenceAPI..createDocument"></a>

### persistenceAPI~createDocument(collectionName, doc, _user, callback)
createDocument - create a new document, saving the selected object

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| doc | <code>any</code> | the object to persist |
| _user | <code>user.User</code> | the user that performs the operation |
| callback | <code>documentCallback</code> | standard callback, with err (if any) argument and the new document |

<a name="module_persistenceAPI..updateDocument"></a>

### persistenceAPI~updateDocument(collectionName, document_id, doc:any, _user, callback)
updateDocument - save the modification on an existing document

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document |
| doc:any | <code>any</code> | the updated version of the document (only the _payload!) |
| _user | <code>user.User</code> | the user performing the action |
| callback | <code>documentCallback</code> | stndard callback, with err (if any) argument, and the updated version of the document. |

<a name="module_persistenceAPI..deleteDocument"></a>

### persistenceAPI~deleteDocument(collectionName, document_id, _user, callback)
deleteDocument - delete the specified document inside the specified collection

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to remove |
| _user | <code>user.User</code> | the user that performs the action |
| callback | <code>errorCallback</code> | standard callback function, with the err (if any) argumet. |

<a name="module_persistenceAPI..setDocumentPermission"></a>

### persistenceAPI~setDocumentPermission(collectionName, document_id, readable, publicReadable, writable, publicWritable, _user, callback)
setDocumentPermission - set the permission of the selected document

**Kind**: inner method of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to edit |
| readable | <code>Array</code> | an array of groups id that can read the document |
| publicReadable | <code>boolean</code> | if true, the document is public readable |
| writable | <code>Array</code> | an array of groups id that can write the document |
| publicWritable | <code>boolean</code> | if true, the document is public writable |
| _user | <code>user.User</code> | the user performing the operation |
| callback | <code>documentCallback</code> | standard callback, with err argument (if any) and the modified document |

<a name="module_persistenceAPI..collectionsCallback"></a>

### persistenceAPI~collectionsCallback : <code>function</code>
Callback returning an error and an array of available collections

**Kind**: inner typedef of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| _collections | <code>Array.&lt;collection.Collection&gt;</code> | the array of available collections |

<a name="module_persistenceAPI..collectionCallback"></a>

### persistenceAPI~collectionCallback : <code>function</code>
Callback returning an error and a collection

**Kind**: inner typedef of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| _collection | <code>collection.Collection</code> | the collection |

<a name="module_persistenceAPI..errorCallback"></a>

### persistenceAPI~errorCallback : <code>function</code>
Callback returning an error if any

**Kind**: inner typedef of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |

<a name="module_persistenceAPI..documentsCallback"></a>

### persistenceAPI~documentsCallback : <code>function</code>
Callback returning an error and an array of documents

**Kind**: inner typedef of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| _documents | <code>Array.&lt;document.Document&gt;</code> | the array of documents |

<a name="module_persistenceAPI..documentCallback"></a>

### persistenceAPI~documentCallback : <code>function</code>
Callback returning an error and a document

**Kind**: inner typedef of <code>[persistenceAPI](#module_persistenceAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| _document | <code>document.Document</code> | the document |

