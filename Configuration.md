# portalTS Configuration

Configuration can be performed directly modifying files or using command line arguments.
Each command line argument are structured as follows:

```bash
--arg-name=value
```

The command line arguments will always override the files configuration.

## Accessing the database
It is possible to modify the database access editing the file `config/persistence/config.ts` from the root of portalTS.
The original file looks like:

```typescript
export var config = {
    'url' : 'mongodb://localhost/portalts'
}
```

This file exports a `config` object, containing the property `url`. You can format the `url` using the MongoDB convention, as explained [here](https://docs.mongodb.com/manual/reference/connection-string/).

It is also possible to modify the database connection using parameters. In the following, the complete list of arguments for the database is presented.

* `--db=mongodb://localhost/dbname` to specify the complete mongodb connection url
* `--db-username=user` to specify the username
* `--db-password=password` to specify the password
* `--db-database=dbname` to specify the name of the database
* `--db-host=hostname` to specify the mongodb host
* `--db-port=port` to specify the mongodb port

## Logging
By default, portalTS will write logs on files and on the database. You can modify this configuration editing the `pmodules/logger/loggerAPI.ts` files.

To disable the database logging, you can simply comment out the following lines:

```typescript
require('winston-mongodb').MongoDB;
logger.add(winston.transports.MongoDB, {
    db: 'mongodb://localhost/portallogs'
});
```

or you can modify the `db` property in order to use a different database ([here](https://docs.mongodb.com/manual/reference/connection-string/) more information on the url format).
It is possible to modify this property also with the following arguments:

* `--logger-db-disable` to disable the database logging
* `--logger-db=mongodb://localhost/dbname` to specify the complete mongodb connection url
* `--logger-db-username=user` to specify the username
* `--logger-db-password=password` to specify the password
* `--logger-db-database=dbname` to specify the name of the database
* `--logger-db-host=hostname` to specify the mongodb host
* `--logger-db-port=port` to specify the mongodb port

The logging module uses the Winston library to perform logging, so you can edit the file as you prefer, following the Winston documentation, that can be founded [here](https://github.com/winstonjs/winston).



## Sending email
To correctly send emails from your portalTS instance (for example to confirm user registration), you need to configure the Mailer module.
The Mailer module uses the [Nodemailer](http://nodemailer.com/) library so sending emails, so you can add different transporter objects.
You need to modify the file `pmodules/mailer/controllers/index.ts`. You can easily modify the following code

```typescript
// create reusable transporter object using the default SMTP transport
// check http://nodemailer.com/ for more information about how to configure your transport layer!
var transporter = nodemailer.createTransport({
    host: 'your-host.com',
    port: 25,
    auth: {
        user: 'user@your-host.com',
        pass: 'password'
    },
    authMethod: 'PLAIN',
    secure: false,
    tls: { rejectUnauthorized: false },
    debug: true
});
```

to adapt it to your needs.


## Modify the Redis server
portalTS uses Redis to store users session, in order to maintain the session also between different instances of the portal.
The [RedisStore](https://github.com/tj/connect-redis) library is used to connect to the Redis Server, so please refer to its documentation for the correct configuration.

To change the RedisStore configuration, you need to modify the `options` object in the `pmodules/users/controllers/0_index.ts` as follows:

```typescript
var options = {};
app.use(expressSession({
    secret: 'P0rTalTSisAgreatToolForFastDev12309asdjcsdioTRAP',
    resave: true,
    saveUninitialized: true,
    store: new RedisStore(options),
}));
```

You can notice that the `options` object is empty by default.

It is possible to modify the `options` object also using the command line argument `--session-redis`. In this case, it is necessary to encode a JSON object as value of the argument. For example: `--session-redis={\"host\":\"localhost\",\"port\":6379}`.

## Modify the portalTS HTTP port
By default, portalTS uses the 8080 port. You can modify this behavior editing the `app.ts` file, editing the definition of the `portNumber` variable.

It is possible to modify the port using the argument `--port=portNumber`.

## Cluster mode
By default, portalTS is executed as a standard single-process node application. It is possible to execute it in cluster mode, simply specifying the `--cluster` argument. In this case, a number of processes equals to the number of CPUs available will be forked.
If is possible to customize the number of forked processes by specifying their number in the `cluster` argument. For example, `--cluster=2` will start a clusterized portalTS application with two processes.

## Installation
PortalTS comes with an Installation module that creates a basic portal installation at the first boot. During this process, the user is asked thought the command line to enter an username and a password to create a new administration user.
It is possible to bypass the command line steps specifying the username and password with command line arguments. In this case, it is necessary to specify the two following arguments:
* `--installation-user=<username>` indicates the username of the new user
* `--installation-password=<password>` indicates the password of the new user
