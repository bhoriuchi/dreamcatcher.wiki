# Authentication
---
Authentication is a requirement for most web services, and there are many ways to provide it. In order to provide granular control of your API's, dreamcatcher allows you to provide your own authentication functions and apply them to each method of each endpoint. Authentication functions can be as simple as a boolean value, or incredibly complex. The request object is passed as the only parameter to the authentication function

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