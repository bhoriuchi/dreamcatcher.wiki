# Action Endpoints
---
Occasionally you will want to create an endpoint that does not have a table associated with it in the database. Typically this endpoint is used to invoke an action or process. dreamcatcher supports this type of endpoint by defining a table schema with no database column types and a custom handler in the _rest extension.

##### Example
```js
var schema = {
  actionEndpoint: {
    _rest: {
      pluralize: false,   // do not add an s to the end of the endpoint path
      service: {
        path: '/actions'  // add a service path
      },
      methods: {
        GET: {
          auth: dream.auth.basic,
          handler: function(req, res, next) {   // custom handler
            res.send({"message": "this would produce an action without creating a data model"});
            next();
          }
        }
      }
    }
  }
};
```