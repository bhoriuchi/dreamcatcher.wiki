# Set-Up & Require
---
There are a few options for requiring the dreamcatcher module. Essentially an instance of knex, bookshelf, knex-schemer, and bookshelf-factory are required. dreamcatcher can create all four of these for you given a knex database configuration, or you can specify each individually if you have already required them in your project.

You can also specify restify server options in the rest field for the config you pass to dreamcatcher. rest.port will default to 8080 if not specified, and rest.server will default null.

---
##### Example of Database config argument and rest options
```js
// create a database connection config
var config = {
    "client": "mysql",
    "connection": {
        "host": "127.0.0.1",
        "user": "db",
        "password": "password",
        "database": "test",
        "charset": "utf8"
    },
    rest: {
        port: 8081,
        server: {
            formatters: {
                'application/foo': function formatFoo(req, res, body) {
                    if (body instanceof Error)
                        return body.stack;
                    if (Buffer.isBuffer(body))
                        return body.toString('base64');
                    return util.inspect(body);
                }
            }
        }
    }
};

// require the package and pass the config
var dream = require('dreamcatcher')(config);
```
