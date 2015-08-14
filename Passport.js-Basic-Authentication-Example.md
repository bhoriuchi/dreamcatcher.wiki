Editing Passport.js Basic Authentication Example
---
Passport.js is a popular module for authentication. Support for passport.js style authentication has been built into dreamcatcher as of version **0.1.3**. The following guides you through implementing basic authentication and assumes you have a table in your database named user with the fields username and password. It also assumes that the password has been hashed using [password-hash](https://github.com/davidwood/node-password-hash)

---
#### Step 1 ***app.js***
* In your main application file, import passport, passport-http, and dreamcatcher 
* In provide a use value in the rest configuration that is an array with passport.initialize() included. This will set passport up as middleware in dreamcatcher
* create a basic authentication strategy that looks up the user and validates the password specified and calls done() with the result
* inject the passport module into the dreamcatcher instance so that is can be called by the schema
* then get the routes and run the server

```js
// require the passport modules we will use
var passport      = require('passport');
var BasicStrategy = require('passport-http').BasicStrategy;

// create a dreamcatcher config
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
		use: [passport.initialize()]   // set passport middleware up
	}
};

// import dreamcatcher and your schema
var dream     = require("dreamcatcher")(config);

// we pass in the dreamcatcher object here so that when we inject passport into dreamcatcher
// we can call passport in the schema. this will make sense in the schema section
var schema    = require('./yourschema')(dream);

// create a new basic strategy that will look in the database for the user and validate
// the password supplied
passport.use(new BasicStrategy(function(username, password, done) {
	return dream.knex('user').where('username', username).then(function(results) {
		if (results.length > 0 && results[0].hasOwnProperty('password')) {
			return done(null, dream.passwordHash.verify(password, results[0].password));
		}
		return done(null, false);
	});
}));

// inject the passport instance into the dreamcatcher instance
dream.passport = passport;

// get the routes
var routes = dream.getRoutes(schema);

// run the server
dream.run(routes);

```

#### Step 2 ***schema***
* now we can supply a passport.js authentication function in the rest definition of the model schema
* notice that the auth function is dream.passport.authenticate('basic', {session: false}). since we injected passport into the dream catcher instance and passed the dreamcatcher instance to the schema, we can reference it from the schema
```js
// v0.1.0 survivor model

module.exports = function (dream) {
	
	return {
        sid: {
            type: dream.schemer.constants.type.integer,
            primary: true,
            increments: true,
            views: ['summary']
        },
        name: {
            type: dream.schemer.constants.type.string,
            size: 100,
            views: ['summary']
        },
        groups: {
            belongsToMany: 'group'
        },
        notes: {
            type: dream.schemer.constants.type.string,
            size: 200,
            nullable: true,
            defaultTo: 'default notes'
        },
        _rest: {
            methods: {
                HEAD: {
                    auth: dream.passport.authenticate('basic', {session: false})
                },
                GET: {
                    auth: dream.passport.authenticate('basic', {session: false})
                },
                POST: {
                    auth: dream.passport.authenticate('basic', {session: false})
                },
                PUT: {
                    auth: dream.passport.authenticate('basic', {session: false})
                },
                DELETE: {
                    auth: dream.passport.authenticate('basic', {session: false})
                }
            }
        }
    };
};
```