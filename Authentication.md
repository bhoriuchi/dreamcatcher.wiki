# Authentication
---
Authentication is a requirement for most web services, and there are many ways to provide it. In order to provide granular control of your API's, dreamcatcher allows you to provide your own authentication functions and apply them to each method of each endpoint. Authentication functions can be as simple as a boolean value, or incredibly complex. The request object is passed as the only parameter to the authentication function. Authentication functions should return **true** if the request has been authenticated, **false** otherwise

A **basic authentication** function has been included and requires a table named "user" with fields named "username" and "password". The password field must have a hashed password using [password-hash](https://github.com/davidwood/node-password-hash). Basic authentication can be used by specifying *dream.auth.basic* in the auth parameter

A **whitelist authentication** function has also been included and requires a table named "whitelist" with a field named "ipAddress". Optionally the fields "route" and "method" can be added to allow selective access to resources. Whitelist authentication can be used by specifying *dream.auth.whitelist* in the auth parameter


<br>

##### Example of authentication definitions in the schema
---
in this example the HEAD method will always be allowed, the DELETE method will never be allowed, and the rest of the methods will be run through the built-in basic authentication function
```js
var dream  = require('dreamcatcher')(config);

var schema = {
    group: {
        id: {
            type: dream.schemer.constants.type.integer,
            primary: true,
            increments: true
        },
        name: {
            type: dream.schemer.constants.type.string,
            size: 100,
            views: ['summary']
        },
        _rest: {
            methods: {
                HEAD: {
                    auth: true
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
                    auth: false
                }
            }
        }
    }
};
```

##### Example of an authentication function
```js
var basicAuth = function(req) {

  // check that all the basic properties exist and have valid values
  if (req.hasOwnProperty('authorization') &&
    req.authorization.hasOwnProperty('scheme') &&
    req.authorization.scheme === 'Basic' &&
    req.authorization.hasOwnProperty('basic') &&
    req.authorization.basic.hasOwnProperty('username') &&
    req.authorization.basic.hasOwnProperty('password') &&
    req.authorization.basic.username !== null &&
    req.authorization.basic.username !== '' &&
    req.authorization.basic.password !== null &&
    req.authorization.basic.password !== '') {
			
    var basic = req.authorization.basic;
		
    return knex('user').where('username', basic.username).then(function(results) {
      if (results.length > 0 && results[0].hasOwnProperty('password')) {
        return passwordHash.verify(basic.password, results[0].password);
      }
      return false;
    });
  }
  else {
    return new Promise(function(resolve) {
      resolve(false);
    });
  }
};
```