### Warning ###
You need to install NodeJS (> 4.0), MongoDB (version 3.2!!) and Redis!

#### Why MongoDB? ####
MongoDB is necessary to store all the data

#### Why Redis? ####
Redis is necessary to manage user sessions on the different web pages of the portal.

# Installation Process #

* Install the portalTS CLI utility
```
npm install -g portalts
```

portalts is a simple CLI utility that will help you to create a new portalTS instance. Moreover, it will help you to create new modules!

* Create a new instance of portalTS
```
portalts create <folderName>
```


* Install the dependences
```
cd <folderName>
npm install
```

This command will install all the necessary node dependences. Moreover, it will install `gulp` and `bower` globally. Finally, it will automatically run the `gulp bower` and `gulp build` commands. The first command will install the all necessary bower dependencies for each module, while the latter will execute the Typescript compiler, in order to generate all the Javascript files starting from the Typescript source code.

* Run portalTS:

```
cd build
node app
```
The first time, portalTS asks you to create a new administration user, and it sets up all the necessary stuff
