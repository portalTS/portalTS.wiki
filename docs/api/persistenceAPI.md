## Functions

<dl>
<dt><a href="#getCollections">getCollections(callback:)</a></dt>
<dd><p>getCollections - returns the list of available collections.</p>
</dd>
<dt><a href="#createCollection">createCollection(name:string, callback:)</a></dt>
<dd><p>createCollection - create a new collection with the specified name. It is necessary to specify the user that perform the action.</p>
</dd>
<dt><a href="#deleteCollection">deleteCollection(name:string, callback:)</a></dt>
<dd><p>deleteCollection - delete the collection with the specified name</p>
</dd>
<dt><a href="#searchDocuments">searchDocuments(collectionName:string, where:any, fields:string, pagination:any, callback:(err:any)</a></dt>
<dd><p>searchDocument - Retrieve documents of the specified collection</p>
</dd>
<dt><a href="#getDocument">getDocument(collectionName:string, document_id:string, callback:(err:any)</a></dt>
<dd><p>getDocument - Retrieve the selected document of the selected collection</p>
</dd>
<dt><a href="#createDocument">createDocument(collectionName:string, doc:any, callback:(err:any)</a></dt>
<dd><p>createDocument - create a new document, saving the selected object</p>
</dd>
<dt><a href="#updateDocument">updateDocument(collectionName:string, document_id:string, doc:any, callback:)</a></dt>
<dd><p>updateDocument - save the modification on an existing document</p>
</dd>
<dt><a href="#deleteDocument">deleteDocument(collectionName:string, document_id:string, callback:)</a></dt>
<dd><p>deleteDocument - delete the specified document inside the specified collection</p>
</dd>
<dt><a href="#setDocumentPermission">setDocumentPermission(collectionName:, document_id:string, readable, publicReadable:boolean, writable, publicWritable:boolean, _user:, callback:)</a></dt>
<dd><p>setDocumentPermission - set the permission of the selected document</p>
</dd>
</dl>

<a name="getCollections"></a>

## getCollections(callback:)
getCollections - returns the list of available collections.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| callback: | <code>type</code> | standard callback function, with parameters err (if any) and the array of available collections |

<a name="createCollection"></a>

## createCollection(name:string, callback:)
createCollection - create a new collection with the specified name. It is necessary to specify the user that perform the action.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| name:string | <code>type</code> | the name of the new collection |
| _user:user.User | <code>type</code> | the user that creates the collection |
| callback: | <code>type</code> | standard callback function, with the parameters err (if any) and the new collection. |

<a name="deleteCollection"></a>

## deleteCollection(name:string, callback:)
deleteCollection - delete the collection with the specified name

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| name:string | <code>type</code> | the name of the collection to delete |
| callback: | <code>type</code> | standard callback function, with the parameters err (if any) |

<a name="searchDocuments"></a>

## searchDocuments(collectionName:string, where:any, fields:string, pagination:any, callback:(err:any)
searchDocument - Retrieve documents of the specified collection

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName:string | <code>type</code> | the collection name |
| where:any | <code>type</code> | the where clause to select documents, following mongodb conventions |
| fields:string | <code>type</code> | A list of fields to return, separated by comma (null or empty means get everything) |
| pagination:any | <code>type</code> | An object containing two property: limit, indicating the maximum number of elements to return and offset, indicating the number of elements to skip starting from the first. If null, all documents will be returned |
| _user:user.User | <code>type</code> | the user that perform the operation |
| callback:(err:any | <code>type</code> | standard callback function, with the err argument (if any) and retrieving the array of Document |

<a name="getDocument"></a>

## getDocument(collectionName:string, document_id:string, callback:(err:any)
getDocument - Retrieve the selected document of the selected collection

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName:string | <code>type</code> | the name of the collection |
| document_id:string | <code>type</code> | the id of the document to retrieve |
| _user:user.User | <code>type</code> | the user performing the operation |
| callback:(err:any | <code>type</code> | standard callback function, with err argument (if any) and the retrieved document. |

<a name="createDocument"></a>

## createDocument(collectionName:string, doc:any, callback:(err:any)
createDocument - create a new document, saving the selected object

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName:string | <code>type</code> | the name of the collection |
| doc:any | <code>type</code> | the object to persist |
| _user:user.User | <code>type</code> | the user that performs the operation |
| callback:(err:any | <code>type</code> | standard callback, with err (if any) argument and the new document |

<a name="updateDocument"></a>

## updateDocument(collectionName:string, document_id:string, doc:any, callback:)
updateDocument - save the modification on an existing document

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName:string | <code>type</code> | the name of the collection |
| document_id:string | <code>type</code> | the id of the document |
| doc:any | <code>type</code> | the updated version of the document (only the _payload!) |
| _user:user.User | <code>type</code> | the user performing the action |
| callback: | <code>type</code> | stndard callback, with err (if any) argument, and the updated version of the document. |

<a name="deleteDocument"></a>

## deleteDocument(collectionName:string, document_id:string, callback:)
deleteDocument - delete the specified document inside the specified collection

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName:string | <code>type</code> | the name of the collection |
| document_id:string | <code>type</code> | the id of the document to remove |
| _user:user.User | <code>type</code> | the user that performs the action |
| callback: | <code>type</code> | standard callback function, with the err (if any) argumet. |

<a name="setDocumentPermission"></a>

## setDocumentPermission(collectionName:, document_id:string, readable, publicReadable:boolean, writable, publicWritable:boolean, _user:, callback:)
setDocumentPermission - set the permission of the selected document

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| collectionName: | <code>type</code> | string the name of the collection |
| document_id:string | <code>type</code> | the id of the document to edit |
| readable | <code>type</code> | an array of groups id that can read the document |
| publicReadable:boolean | <code>type</code> | if true, the document is public readable |
| writable | <code>type</code> | an array of groups id that can write the document |
| publicWritable:boolean | <code>type</code> | if true, the document is public writable |
| _user: | <code>type</code> | user.User       the user performing the operation |
| callback: | <code>type</code> | standard callback, with err argument (if any) and the modified document |

