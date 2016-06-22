# TODO APP Tutorial
This tutorial describes how to create a new portalTS module. The module allows users to maintain a simple
todo-list developed as an AngularJS application.
The module will use the persistenceAPI to save and retrieve user-based todo lists.

## Requirements

You need to have a running MongoDB and Redis servers running.

Execute the following commands in order to download and build a new instance of portalTS

```bash
npm install -g gulp
npm install -g portalts
portalts create todoPortal
cd todoPortal
npm install
gulp bower
gulp build
```

To run portalTS and complete the installation, creating a new administration user, execute the following command:

```bash
cd build
node app
```

You will be able to reach the portalTS instance at http://localhost:8080.


## Create a new module
To create a new module, you simple need to run the following command:

```bash
portalts module create todoModule
```

Remember to run this command inside the portalTS root folder, and not from the `build` folder.

This command automatically generates a module, with the name `todoModule`.
If you open the `pmodules/modules.json` file, you can notice that, in the modules array, just before the `404`, there is the `todoModule`. This indicates that the todoModule will be loaded by portalTS during the boot phase, and it is
loaded before the `404` module (that manages different errors such as 404 and 500 errors).
Moreover, in the `pmodules` directory, you can find a new `todoModule` folder, containing the controllers/public/views folders.
Inside the controllers directory, a preconfigured controller, named `index.ts`, has been automatically created.
Inside the controller a route to the root of the module is available.

In order to use the new module, you need to compile it. To do it, you just need to run the following command:

```bash
gulp build
```

You can now restart portalTS (`cd build; node app`) and at http://localhost:8080/todoModule/ you can visualize the new web page, served by the just created `todoModule`.


## Create a new menu element
The next step is to add a new element on the menu, and to link it to the new `todoModule`.
To do this, you can follow these steps:
* go to the administration menu
* select the CMS tab and then the MENU tab
* click on 'Add Menu Element' button
* enter a title, such as 'Todo'
* select external resource and enter `/todoModule` as External URL.
* click on the 'Save' button.

The new menu element is created, but it is visible only to administration users. Since we want to persist the todo-list for each user, we want that this menu element is visible only to registered user. So, we can search for the newly menu element in the menu list and click on the 'lock' button to modify its permission. In the popup, you need to select 'Restricted' as 'Access type', and check the 'Registered' group in the 'Can be accessed by' list. Save the settings and test the visibility of the menu element, both with a logged in user and as a unlogged user.

With this modification, the menu element is available only to registered users, but the route, defined in the `index.ts` controller, is still public. Indeed, if an unregistered user try to reach http://localhost:8080/todoModule/, the web page is displayed. To ensure that only registered users can reach this page, we need to modify the `index.ts` controller.
Add the following line after the import of the `cmsAPI` library:
```typescript
import usersAPI = require('../../users/usersAPI');
```
Then, you need to modify the definition of the route from:
```typescript
router.get('/', (req, res) => {
```
to:
```typescript
router.get('/', usersAPI.isAuth, (req, res) => {
```
The `isAuth` is a middleware function, defined in the `usersAPI` library. The function ensures that only registered users can reach the route. If an unregistered user try to request the URL, she/he will be automatically redirected to the portalTS home page.

Remember to rebuild and restart portalTS to see this modification.

## Initialize the AngularJS app
The next step is to create the AngularJS app, that is the core of the module.
First of all, we need to install the AngularJS library. We use `bower` to manage the dependencies for front-end application. So, let's init it using the following commands (starting from the root folder of portalTS):

```bash
cd pmodules/todoModule/public
bower init
```
you can enter the name and the description that you prefer, or let them empty and use the bower default values.

Once bower is initialized, we can add the `AngularJS` dependency:

```bash
bower install --save angular
```

Now, we can create a new `ejs` template inside the views folder, with the name `todo_index.ejs`. This will be also our index for the `todoModule`.
You can use the following html as the base of the `todo_index.ejs` template. It is a simple `div`, that initialized an AngularJS application. At the end, the AngularJS library file is loaded.

```html
<div ng-app="todoApp">

    <h1>Todo List</h1>


</div>

<script src="/todoModule/bower_components/angular/angular.js"></script>
<script src="/todoModule/todo.js"></script>
```

As you can image from the last line of the `ejs` template, we also need to create a javascript file, named `todo.js`, inside the `public` folder of the todoModule.

You can put the following code in the `todo.js` file:
```javascript
var app = angular.module('todoApp', []);
```

For the moment, it doesn't do anything then the definition of the todoApp.


In order to see the new template in action, we need to modify the `index.ts` controller. We simply need to render the `todo_index.ejs` template, modifying the arguments of the `cmsAPI.render` function as follows:

```typescript
cmsAPI.render(req, res, {title: 'Todo List', path:'../../todoModule/views/todo_index'});
```

You can notice the `../../todoModule/views/`. This is necessary since the template is loaded as a relative path starting from the views folder of the cms module. Thus, it needs to go up in the directory tree, and then to go down to reach the correct folder.

For the last time, you need to rebuild and restart the portalTS instance. All the further modifications will be only on templates and  static files, so you don't need to rebuild and restart the system.

## Create the view and the logic
The todo application is very simple, and it is based on the example available on the AngularJS official site.
The todos are displayed in a checkbox list, and a simple form allows to add new todos.

First, let's add some style. Create a new `todo.css` file inside the public folder of the `todoApp` module with the following content:
```css
.todoapp-container {
    padding: 20px;
}

label {
    font-size: 20px;
}

.done-true {
    text-decoration: line-through;
    color: #DDD;
}

.unstyled {
    list-style-type: none;
    padding-left: 5px;
}

.checkbox {
    margin-top: 8px;
}
```

In the `todo.js` file, create a new controller, named `todoController` as follows:
```javascript
app.controller('todoController', function($scope) {
    $scope.todoList = [];

    $scope.addTodo = function() {
        if (!$scope.todoText) return;
        $scope.todoList.push({text:$scope.todoText, done:false});
        $scope.todoText = '';
    }
});
```

Finally, you need to update the template. For simplicity, the complete `todo_index.ejs` is the follow:
```html
<div ng-app="todoApp" class="todoapp-container">

    <h1>Todo List</h1>
    <div ng-controller="todoController">
        <ul class="unstyled">
            <li ng-repeat="todo in todoList">
                <div class="checkbox">
                    <label>
                        <input type="checkbox" ng-model="todo.done"> <span class="done-{{todo.done}}">{{todo.text}}</span>
                    </label>
                </div>
            </li>
        </ul>
        <form ng-submit="addTodo()">
            <div class="input-group">
                <input type="text" class="form-control" ng-model="todoText" size="30" placeholder="Add new todo here">
                <span class="input-group-btn">
                    <input class="btn btn-primary" type="submit" value="Add">
                </span>
            </div>
        </form>
    </div>


</div>

<script src="/todoModule/bower_components/angular/angular.js"></script>
<script src="/todoModule/todo.js"></script>
```


Now, open a new tab on your terminal, go in the root folder of portalTS, and execute the following command:
```bash
gulp copy
```

This command copies all the resources and static files from the `pmodules` folder into the `build` folder. If you refresh your web page, you can see the new version of the `todoModule`, where you can add new todos.

## Save the todo-list in the database
The simplest way to save and retrieve the todo-list in the database is to use the PersistenceAPI module. The PersistenceAPI module implements an AngularJS service with the all necessary functions to save your data without any effort.

Firstly, you need to add the PersistenceAPI Angular library in your `todo_index.ejs` template in the following order:
```html
<script src="/todoModule/bower_components/angular/angular.js"></script>
<script src="/api/persistence.js"></script>
<script src="/todoModule/todo.js"></script>
```

Since `persistence.js` is an AngularJS module, you need to specify it as a dependency of the `todoApp` in the `todo.js` file:
```html
var app = angular.module('todoApp', ['Persistence']);
```

The PersistenceAPI module defines collections and documents. A document is a single information that you want to save. Documents are grouped in a collection and each document must belong to one collection. Each document is available by default only to its creator user, but the policy can be changed.

In our example, we will create a new collection, called `todos`. Any todo will be a document of the `todos` collection. Each user will see only the todos created by himself.

To create a new collection you can use in the Administration interface the API tab. In this page you can use the auto-generated Swagger UI to perform web services request. To create a new collection, you need to perform a POST request to the `/collections` end point.
Inside the body put the following JSON:
```json
{
    "name": "todos"
}
```

and then click the "try it out" button. In the "Response Body" box, you can see something like that:
```json
{
  "result": "OK",
  "data": {
    "__v": 0,
    "name": "pmodules__persistence__todos",
    "created_by": "56bccdd92b16bb8b7c130724",
    "created_at": "2016-05-20T13:35:57.631Z",
    "_id": "573f12bd37d0a27517e83b46"
  }
}
```

indicating that a new collection is successfully created.

Now, you need to modify the `todoController` in order to load and save the todos from the persistenceAPI. The new controller will be the following:

```javascript
app.controller('todoController', function($scope, Persistence) {
    $scope.msg = null;
    $scope.todoList = [];
    $scope.load = function() {
        $scope.msg = "Loading...";
        Persistence.getDocuments('todos', null, function(err, docs) {
            $scope.todoList = docs;
            $scope.msg = null;
        });
    };
    $scope.load();


    $scope.addTodo = function() {
        if (!$scope.todoText) return;
        $scope.msg = "Inserting...";
        var todo = {text:$scope.todoText, done:false};
        Persistence.createDocument('todos', todo, function(err, res) {
            $scope.todoList.push(res);
            $scope.msg = null;
        });
        $scope.todoText = '';
    }


    $scope.update = function(index) {
        $scope.msg = "Updating...";
        Persistence.saveDocument('todos', $scope.todoList[index], function(err, doc) {
            $scope.todoList[index] = doc;
            $scope.msg = null;
        });
    }
});
```

You can notice that the Persistence service is injected as the second argument of the controller function.
A new variable, `$scope.msg`, is defined and used to notify the user on network data transfers.
A new function, named `$scope.load`, is defined. Its aim is to load the todos from the `todos` collection, using the `Persistence.getDocuments` function.
The `$scope.addTodo` function is enchanted. Instead of directly add the new todo in the `$scope.todoList` array, the `Persistence.createDocument` function is called, to create a new entity (the new todo) in the `todos` collection. Only the result of this function (the new document) is added to the `$scope.todoList` array.

The `$scope.updated` function is called when the user click on the checkbox of a todo. This function is necessary since the todo document must be updated. To update the document the `Persistence.saveDocument` function is used.

Finally, it is also necessary to update the `todo_index.ejs` template as follows:
```html
<div ng-app="todoApp" class="todoapp-container">

    <h1>Todo List</h1>
    <div ng-controller="todoController">
        <ul class="unstyled">
            <li ng-repeat="todo in todoList">
                <div class="checkbox">
                    <label>
                        <input type="checkbox" ng-model="todo._payload.done" ng-change="update($index)"> <span class="done-{{todo._payload.done}}">{{todo._payload.text}}</span>
                    </label>
                </div>
            </li>
        </ul>
        <form ng-submit="addTodo()">
            <div class="input-group">
                <input type="text" class="form-control" ng-model="todoText" size="30" placeholder="Add new todo here">
                <span class="input-group-btn">
                    <input class="btn btn-primary" type="submit" value="Add">
                </span>
            </div>
        </form>
        <span ng-show="msg">{{msg}}</span>
    </div>


</div>

<script src="/todoModule/bower_components/angular/angular.js"></script>
<script src="/api/persistence.js"></script>
<script src="/todoModule/todo.js"></script>
```

You can notice that you need to use `todo._payload` instead of `todo` to access the todo data. This is necessary because the PersistenceAPI returns object as follows:
```json
{
      "_id": "573f194537d0a27517e83b76",
      "_updated_at": "2016-05-20T14:06:15.160Z",
      "_created_at": "2016-05-20T14:03:49.829Z",
      "_collection": "573f12bd37d0a27517e83b46",
      "_author": "56bccdd92b16bb8b7c130724",
      "_public_readable": false,
      "_public_writable": false,
      "_payload": {
        "done": true,
        "text": "Your todo text"
      },
      "__v": 1,
      "_updates": []
  }
```
Your original todo is inside the `_payload` property. The other properties are metadata, that are necessary to maintain policy access  and other informations, like the id of the document and the creation and update dates of the document.
