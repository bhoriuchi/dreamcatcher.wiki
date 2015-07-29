# Routes
---
Creating a basic dreamcatcher webservice requires two methods. The first method is **getRoutes**, which looks at all of the schemas and creates an array of route definitions that can be consumed by the **run** method

### Route Definition
---
A route definition contains a method, path, version, and handler function. The **getRoutes** method will automatically create an array of route definitions for you based on the schema passed, but you can optionally add custom definitions to the array before the array is passed to the **run** method

##### Example
```js
var routeDef = {
  method: 'GET',
  path: '/survivors/:id',
  version: '0.1.0',
  handler: function(req, res, next) {
    ...
    next();
  }
};
```

### getRoutes method
---
**getRoutes** returns an array of route definitions that can be consumed by **run**

```js
var routes = dream.getRoutes(schemas);
```