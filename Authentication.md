# Authentication
---
**Updated in version 0.1.3** to support passport.js

Authentication is a requirement for most web services, and there are many ways to provide it. In order to provide granular control of your API's, dreamcatcher allows you to provide your own authentication functions and apply them to each method of each endpoint. Authentication functions can be as simple as a boolean value, or incredibly complex. In general, the authentication function should take the standard (req, res, next) as its arguments and call next() if successful or send an error message and call end() if authentication fails

Authentication is chained before the operation handler so it is important that on successful authentication your function call next()

With this approach, you can use modules like passport.js to authenticate.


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
// Author: Branden Horiuchi <bhoriuchi@gmail.com>
// Description: basic authentication example. this example assumes
//              that there is a table in the model database named user
//              that has a field named username and a field named password
//              that has a password that has been hashed using password-hash


module.exports = function(config) {
	

	var passwordHash = config.passwordHash;
	var knex         = config.knex;
	var Promise      = config.promise;
	var STATUS       = config.HttpStatus;

	
	// create a basic authentication function that will be called and its return
	// value will be evaluated in which function to call
	function basicAuth(req) {

		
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
	}
	
	// return the function that will do the actual authentication and callback
	return function(req, res, next) {
		

		// call the basic authentication function and evaluate its results
		basicAuth(req).then(function(validated) {
			
			if (validated) {
				next();
			}
			else {
				res.send(STATUS.UNAUTHORIZED.code, STATUS.UNAUTHORIZED);
				res.end();
			}
		});
	};
};
```