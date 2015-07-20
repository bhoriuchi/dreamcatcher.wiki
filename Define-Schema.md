# Define Schema
---
dreamcatcher extends the [knex-schemer schema definition format](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) aka the **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)** that has been extended with [bookshelf-factory schema extensions](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema) and dreamcatcher rest extensions. Before moving on it is recommended that you familiarize yourself with both [knex-schemer](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition) and [bookshelf-factory](https://github.com/bhoriuchi/bookshelf-factory/wiki/Define-Schema) definition documentation.

---
##### REST Extension
---
In order for dreamcatcher to build routes for a model defined in **[KSDF](https://github.com/bhoriuchi/knex-schemer/wiki/Schema-Definition)**, a "**_rest**" field needs to be added to the definition. This field contains the allowed methods for the model along with authentication options

---
##### _rest field format
The **_rest** object should contain an object defined as follows

```js
...
_rest: {
    methods: {
        <Method>: {
            auth: <optional authentication function>
        },
        <Method>: {
            auth: <optional authentication function>
        }
        ...
    }
},
...
```

##### Example
In this example the survivor model will allow methods HEAD, GET, POST, PUT, and DELETE to anyone since there is no authentication function specified
```js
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