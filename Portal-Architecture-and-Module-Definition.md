# Architecture #

The architecture of PortalTS is based on modules. A **module** is a very generic component and its aim is to implement a precise feature. A module can depend on other modules, since it can use functionalities exposed by lower level modules to implements higher level features.

Modules must be located in the _pmodules_ folder and they are loaded during the boot phase in the order specified in the _modules.json_ file.
PortalTS can be executed also without modules (though it is not very useful). In this case, an empty Express application will be started, but no routes will be defined.

The _modules.json_ is just a JSON object with a property named _modules_. _modules_ is a simply array of strings, and each string is the name of the module to load. Modules will be loaded in the same order as they appear in the array.

# Module #

A module is a folder and must have the following structure:

* controllers
* public
* views
* models
* libs
* config.json

The name of the module correspond to the name of its folder. So, a folder named `foo` inside the
`pmodules` directory correspond to a module named `foo`.

## config.json ##
`config.json` is a simple JSON file containing additional metadata of the module. At least, it must contain the following properties:

* `name`, indicating a readable name of the module,
* `description`, a description of the purpose of the module.

This informations will be displayed on the Administration Interface, where a summary of the all installed modules is available.

Other properties can be specified and will be discussed in the appropriate wiki page.

### config.json Example ###
````json
{
    "name":"Users",
    "description":"User management module with administration page."
}
````

## Controllers ##
Controllers must be a folder. It can be used to define different controllers.
Each controller must be a Typescript file containing a Typescript class implementing the `ppackage.Package` interface.
Each controller will be automatically loaded by PortalTS in alphabetical order.

If the module doesn't need to implement any controller, this folder can be empty or can not exist.

Thanks to the `ppackage.Package` interface, a controller can define an [express.Router](http://expressjs.com/guide/routing.html). In order to avoid routing conflicts, each router is mounted with a prefix equals to the module name.
For example, if the `foo` module provide an Express router though the file `controllers/index.ts`, the router will be available at `localhost:8080/foo/`. It is responsibility of the module developer not to define router conflicts on different controllers of the module.

Moreover, it is possible to ask PortalTS to mount a router directly in the root, without adding any prefix. 

### Example ###

```Typescript
import ppackage = require('../../../core/ppackage');
import express = require('express');
var router = express.Router();

router.get('/', (req:express.Request, res:express.Response) => {
    res.send('Hello, World!');
});

router.get('/bar', (req:express.Request, res:express.Response) => {
    res.send('Bar method');
});

export class ExamplePackage implements ppackage.Package {
   
    isRoot(): boolean {
        return false;
    }
    
    init(_app:express.Express):void {

    }

    hasRouter(): boolean {
        return true;
    }

    getRouter(): express.Router {
        return router;
    }
}
```

In this example, if we assume that the name of the module is `example`, two routes are defined.
They are available at the following link:

* http://localhost:8080/example/ --> Hello, World
* http://localhost:8080/example/bar --> Bar method

If the method `isRoot()` returns `true` instead of `false`, the router will be mounted on the root path, and the routes will be available at the following link:

* http://localhost:8080/ --> Hello, World
* http://localhost:8080/bar --> Bar method



## Public ##
Public must be a folder, and it can be used to store static assets, like CSS, images, static html pages, and Javscript files.
The public folder is unique to a module, and it is automatically mounted by PortalTS using the `express.static` function, making all of its files available at `http://localhost:8080/nameOfTheModule/`.

If the module doesn't need to have any static assets, this folder can be empty or can not exist.

For example, if the module name is `example` and inside the public folder there is the `header.png` file, at `http://localhost:8080/example/header.png` it is possible to retrieve the `header.png` file.

## Views ##
Views must be a folder, and it can contain only templates files.
At this moment, the template engine chosen is [EJS](http://ejs.co), and thus all the templates files must be EJS templates.

If the module doesn't need to have any views, this folder can be empty or can not exist.

For example, if you define a template named `foo.ejs`, you can directly use it in your controller using the standard Express function `res.render('foo.ejs', {obj:someObj});`.

Unlike `public assets` and `controller`, all the templates are available together and not in separate spaces. Thus, it is responsibility of the module developer not to overwrite templates of other modules. To avoid this problem, just add a prefix on template file names.



## Other folders ##
Usually, we use also two others folder, that are Models and Libs. These folders are not mandatory, but we think that it is useful to have a common structure to solve commons problems.

We use the Models folder to define Mongoose Schemas and Documents, and the necessary Typescript interfaces.

We use the Libs folder to define Typescript files containing libraries functions. Moreover, we usually develop a library file for each model defined. For example, if we define the `Cat` model, then we have also a library file, called `Cats.ts`, that defines functions to access the `Cat` model. In details, we usually create helper functions to perform query, like a function `getCatByName`, that retrieve all the cats with a specific name.

If the module must exposes an API, we usually create a Typescript file, named `moduleNameAPI.ts`, in the root folder of the module. With this convention, it is straightforward to know if a module exposes an API, and how to access them.

Beside these considerations, there aren't any other restrictions or conventions on the structure of a module or the name of its files.
