### Warning ###
You need to install NodeJS (> 4.0), MongoDB and Redis!

#### Why MongoDB? ####
MongoDB is necessary to store all the data

#### Why Redis? ####
Redis is necessary to manage user sessions on the different web pages of the portal.

# Installation Process #

* Install gulp

```
npm install -g gulp
```

* Download the source code, for example:
```
wget https://github.com/portalTS/portalTS/archive/master.zip
unzip master.zip
```

* Install the dependences inside the project directory
```
npm install
```

* Install bower dependences
```
gulp bower
```

* Build portalTS:

```
gulp build
```


* Run portalTS:

```
cd build
node app
```
The first time, portalTS asks you to create a new administration user, and it sets up all the necessary stuff
