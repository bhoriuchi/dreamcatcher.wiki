# Custom Routes
---
Custom routes can be added if dreamcatcher doesn't provide every route you need. Custom routes can be added to the route list as documented in the [routes section](https://github.com/bhoriuchi/dreamcatcher/wiki/Routes)

Additionally you may want to serve static content. In order to do so you can use restify's [serveStatic](http://mcavage.me/node-restify/#bundled-plugins) plug-in as your route handler

##### Example of serveStatic
```js
// get routes from the schema
var routes = dream.getRoutes(schemas);
			
// add datatables static content to routes
routes.push({
  method: "GET",
  path: /\/datatables\/?.*/,
  handler: dream.restify.serveStatic({
    directory: __dirname + '/public',
    'default': 'index.html'
  })
});
```

A note on using **serveStatic** since it can be confusing. The value of **directory** will be the root directory for static content and the path will be added to the directory. In the above example, the index.html file will need to be located in ./public/datatables/index.html **NOT** ./public/index.html or ./datatables/index.html