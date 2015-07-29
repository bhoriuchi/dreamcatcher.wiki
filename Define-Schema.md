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
    pluralize: <optional boolean to override global pluralize setting>,
    service: {
        path: <optional service path to add>
    },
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

##### Method Parameters
---
The following options are available for each method

<table>

  <!-- START auth -->
  <tr>
    <td colspan=2><b>auth</b></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Authentication function to use. The value can also be a boolean. If not specified, access will be allowed to any request. The authentication function must return true or false or a Promise that resolves to true or false</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>function</i> or <i>boolean</i></td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>
      <table>
        <tr>
          <td>Parameter</td>
          <td>Description</td>
        </tr>
        <tr>
          <td>req</td>
          <td>The request object</td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
GET: {
  auth: false
}
</pre>

or

<pre>
GET: {
  auth: function(req) {
    // custom auth code
    return authenticated;  // boolean value
  }
}
</pre>

    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END auth -->



  <!-- START handler -->
  <tr>
    <td colspan=2><b>handler</b> <i>(available in versions 0.1.2+)</i></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>A custom handler function to use instead of the system generated one. The function will still use the optionally provided authentication function to restrict access</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>function</i></td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>
      <table>
        <tr>
          <td>Parameter</td>
          <td>Description</td>
        </tr>
        <tr>
          <td>req</td>
          <td>The request object</td>
        </tr>
        <tr>
          <td>res</td>
          <td>The result object</td>
        </tr>
        <tr>
          <td>next</td>
          <td>The next function</td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
GET: {
  handler: function(req, res, next) {
    res.send({"message": "this is an example of overriding the handler"});
    next();
  }
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END handler -->



</table>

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

##### Service Parameters
---
In order to define multiple services through a single dreamcatcher server, the service parameter can be used to specify options or group endpoints into multiple services

<table>

  <!-- START path -->
  <tr>
    <td colspan=2><b>path</b> <i>(available in versions 0.1.2+)</i></td>
  </tr>
  <tr>
    <td>Description</td>
    <td>A path to add into the route after the base path and before the resource path</td>
  </tr>
  <tr>
    <td>Value</td>
    <td><i>String</i></td>
  </tr>
  <tr>
    <td>Default</td>
    <td>null</td>
  </tr>
  <tr>
    <td>Example</td>
    <td>
<pre>
// creates  the route http://servername/basePath/resources/resourceName
service: {
  path: 'resources'
}
</pre>
    </td>
  </tr>
  <tr>
    <td colspan=2>&nbsp;</td>
  </tr>
  <!-- END path -->

</table>