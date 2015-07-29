# Define Schema
---
dreamcatcher extends the [knex-schemer schema definition format](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) aka the **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** that has been extended with [bookshelf-factory schema extensions](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema) and dreamcatcher rest extensions. Before moving on it is recommended that you familiarize yourself with both [knex-schemer](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) and [bookshelf-factory](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema) definition documentation.

---
##### REST Extension
---
In order for dreamcatcher to build routes for a model defined in **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)**, a "**_rest**" field needs to be added to the definition. This field contains the allowed methods for the model along with options for handling that method

---
##### _rest field format
The **_rest** field should contain an object defined as follows. The method name is the only required value and can contain an empty object

```js
...
_rest: {
    methods: {
        <Method>: {
            auth: <optional authentication function>,
            handler: <optional custom handler>
        },
        <Method>: {
            auth: <optional authentication function>,
            ...
        }
        ...
    }
},
...
```

##### Example
---
In this example the survivor model will allow methods HEAD, GET, POST, PUT, and DELETE to anyone since there is no authentication function specified
```js
var dream = require('dreamcatcher')(config);
var type  = dream.schemer.constants.type;

var schema = {
    survivor: {
        id: {type: type.integer, primary: true, increments: true, views: ['summary']},
        name: {type: type.string, size: 200, views: ['summary']},
        groups: {belongsToMany: 'group', views: ['summary']},
        station_id: {type: type.integer},
        station: {belongsTo: 'station', views: ['summary']},
        _rest: {
            methods: {
                HEAD: {},
                GET: {},
                POST: {},
                PUT: {},
                DELETE: {}
            }
        }
    }
};
```

##### Example
---
dreamcatcher provides an example authentication function for basic authentication. This function assumes that you have a table named user that has a username and password column and that the password has been hashed using [password-hash](https://github.com/davidwood/node-password-hash). See authentication functions for more specific details but at a high level the auth function takes the request object as its input and should return true or false depending on if the request was successfully authenticated

```js
var dream = require('dreamcatcher')(config);
var type  = dream.schemer.constants.type;

var schema = {
    survivor: {
        id: {type: type.integer, primary: true, increments: true, views: ['summary']},
        name: {type: type.string, size: 200, views: ['summary']},
        groups: {belongsToMany: 'group', views: ['summary']},
        station_id: {type: type.integer},
        station: {belongsTo: 'station', views: ['summary']},
        _rest: {
            methods: {
                HEAD: {
                    auth: function () {
                        return true;
                    }
                },
                GET: {
                    auth: dream.auth.basic
                },
                POST: {
                    auth: dream.auth.basic
                },
                PUT: {
                    auth: dream.auth.basic
                },
                DELETE: {
                    auth: dream.auth.basic
                }
            }
        }
    }
};
```
