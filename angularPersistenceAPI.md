This page describes the `Persistence` AngularJS module that defines high-level methods to interact with the Persistence API Module.
Through this methods, it is possible to perform CRUD operations on documents and collections.

## Enable the `Persistence` module
To use the `Persistence` module, it is necessary to include the source code in the main HTML file of the application:
```html
<script src="/api/persistence.js"></script>
```

Moreover, it is necessary to define the `Persistence` module as a dependence of the AngularJS application:
```Javascript
var app = angular.module('app', ['Persistence']);
```

Finally, it is necessary to inject the `Persistence` service in the AngularJS controllers. For example:
```Javascript
app.controller('exampleController', function($scope, $location, $filter, $timeout, Persistence) {
    //controller logic...
});
```

## Available methods

### Persistence.getCollections(callback)
getCollections - returns the list of available collections.


| Param | Type | Description |
| --- | --- | --- |
| callback | <code>collectionsCallback</code> | standard callback function, with parameters err (if any) and the array of available collections |



### Persistence.createCollection(name, callback)
createCollection - create a new collection with the specified name.



| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the new collection |
| callback | <code>collectionCallback</code> | standard callback function, with the parameters err (if any) and the new collection. |



### Persistence.deleteCollection(name, callback)
deleteCollection - delete the collection with the specified name


| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the collection to delete |
| callback | <code>errorCallback</code> | standard callback function, with the parameters err (if any) |



### Persistence.getDocuments(collectionName, where, callback)
getDocuments - Retrieve documents of the specified collection

The `where` parameter can be directly the 'where' clause, or an object containing:
1. a where clause, in order to filter the results and to return only the needed documents;
2. the fields to retrieve, performing a projection;
3. a pagination criteria, in order to retrieve only a part of the results.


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
| where | <code>any</code> | the where clause to select documents, following mongodb conventions, or an object containing the where, fields and pagination options |
| callback | <code>documentsCallback</code> | standard callback function, with the err argument (if any) and retrieving the array of Document |


### Persistence.getDocumentByID(collectionName, document_id, callback)
getDocumentByID - Retrieve the selected document of the selected collection


| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to retrieve |
| callback | <code>documentCallback</code> | standard callback function, with err argument (if any) and the retrieved document. |


### Persistence.createDocument(collectionName, doc, callback)
createDocument - create a new document, saving the selected object

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| doc | <code>any</code> | the object to persist |
| _user | <code>user.User</code> | the user that performs the operation |
| callback | <code>documentCallback</code> | standard callback, with err (if any) argument and the new document |


### Persistence.saveDocument(collectionName, document, callback)
saveDocument - save the modification on an existing document



| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document:any | <code>any</code> | the document to update |
| callback | <code>documentCallback</code> | standard callback, with err (if any) argument, and the updated version of the document. |



### Persistence.deleteDocument(collectionName, document_id, callback)
deleteDocument - delete the specified document inside the specified collection


| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to remove |
| callback | <code>errorCallback</code> | standard callback function, with the err (if any) argument. |

<a name="module_persistenceAPI..setDocumentPermission"></a>

### Persistence.setDocumentPermission(collectionName, document_id, readable, publicReadable, writable, publicWritable, callback)
setDocumentPermission - set the permission of the selected document


| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>string</code> | the name of the collection |
| document_id | <code>string</code> | the id of the document to edit |
| readable | <code>Array</code> | an array of groups id that can read the document |
| publicReadable | <code>boolean</code> | if true, the document is public readable |
| writable | <code>Array</code> | an array of groups id that can write the document |
| publicWritable | <code>boolean</code> | if true, the document is public writable |
| callback | <code>documentCallback</code> | standard callback, with err argument (if any) and the modified document |
