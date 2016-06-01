# portalTS Configuration

## Accessing the database
It is possible to modify the database access editing the file `config/persistence/config.ts` from the root of portalTS.
The original file looks like:

```typescript
export var config = {
    'url' : 'mongodb://localhost/portalts'
}
```

This file exports a `config` object, containing the property `url`. You can format the `url` using the MongoDB convention, as explained [here](https://docs.mongodb.com/manual/reference/connection-string/).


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

## Modify the portalTS HTTP port
By default, portalTS uses the 8080 port. You can modify this behavior editing the `app.ts` file, editing the definition of the `portNumber` variable.
