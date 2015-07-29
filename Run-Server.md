# Run Server
---
In order to serve the route list, it must be passed into the **run** method

```js
// get the route list from the defined schmeas
var routes = dream.getRoutes(schemas);

// optionally add any custom routes to the route list
routes.push({...});

// run the server using the route list
dream.run(routes);
```